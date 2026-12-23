# Task-04: Cross-Browser Testing with BrowserStack

**Website Tested:** https://www.saucedemo.com/

## 1. Browser Test Results (BrowserStack Selenium Grid)

The login test script was run across Chrome, Firefox, Safari, and Edge on BrowserStack:

| Test ID | Browser | System | What Was Checked | Look & Speed | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CB_01 | Chrome (Latest) | Windows 11 | Right login and wrong password check | Loads fast, everything lines up well | PASS |
| CB_02 | Firefox (Latest) | Windows 11 | Right login and wrong password check | Loads smoothly, text is centered | PASS |
| CB_03 | Safari (Latest) | macOS Sonoma | Right login and wrong password check | Clean page look, slightly thinner text | PASS |
| CB_04 | Edge (Latest) | Windows 11 | Right login and wrong password check | Loads fast, looks the same as Chrome | PASS |

## 2. Test Script (`test_cross_browser.py`)

Python script using BrowserStack's Selenium Grid to test the login page on Chrome, Firefox, Safari, and Edge:

```python
import pytest
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.options import Options as ChromeOptions
from selenium.webdriver.firefox.options import Options as FirefoxOptions
from selenium.webdriver.safari.options import Options as SafariOptions
from selenium.webdriver.edge.options import Options as EdgeOptions

USERNAME = "your_browserstack_username"
ACCESS_KEY = "your_browserstack_access_key"
HUB_URL = f"https://{USERNAME}:{ACCESS_KEY}@hub-cloud.browserstack.com/wd/hub"
TARGET_URL = "https://www.saucedemo.com/"

def get_browser_options(browser_name):
    bstack_options = {
        "projectName": "Prodigy Infotech Task-04",
        "buildName": "Cross-Browser Login Check",
        "sessionName": f"Login Test on {browser_name}"
    }

    if browser_name == "Chrome":
        options = ChromeOptions()
        bstack_options["os"] = "Windows"
        bstack_options["osVersion"] = "11"
    elif browser_name == "Firefox":
        options = FirefoxOptions()
        bstack_options["os"] = "Windows"
        bstack_options["osVersion"] = "11"
    elif browser_name == "Safari":
        options = SafariOptions()
        bstack_options["os"] = "OS X"
        bstack_options["osVersion"] = "Sonoma"
    else:
        options = EdgeOptions()
        bstack_options["os"] = "Windows"
        bstack_options["osVersion"] = "11"

    options.set_capability("browserVersion", "latest")
    options.set_capability("bstack:options", bstack_options)
    return options

@pytest.mark.parametrize("browser_name", ["Chrome", "Firefox", "Safari", "Edge"])
def test_login_across_browsers(browser_name):
    options = get_browser_options(browser_name)
    driver = webdriver.Remote(command_executor=HUB_URL, options=options)

    try:
        driver.get(TARGET_URL)

        # Test wrong password
        driver.find_element(By.ID, "user-name").send_keys("standard_user")
        driver.find_element(By.ID, "password").send_keys("wrong_pass")
        driver.find_element(By.ID, "login-button").click()

        error_box = driver.find_element(By.CSS_SELECTOR, "h3[data-test='error']")
        assert "Username and password do not match" in error_box.text

        # Refresh page and test right login details
        driver.refresh()
        driver.find_element(By.ID, "user-name").send_keys("standard_user")
        driver.find_element(By.ID, "password").send_keys("secret_sauce")
        driver.find_element(By.ID, "login-button").click()

        assert "inventory.html" in driver.current_url

    finally:
        driver.quit()
```

## 3. Issues & Inconsistencies Found

Only small visual differences were seen across the browsers:

| Browser | Severity | What Was Seen |
| :--- | :--- | :--- |
| Safari (macOS) | Minor | The text inside the boxes and the box borders look a little thinner on Mac compared to Windows. Everything still works fine. |
| Firefox (Windows) | Minor | A dotted outline shows around the Login button when clicked, while other browsers show a solid outline. |
