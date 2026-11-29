# Weather App

A static browser app that searches for cities and displays current conditions, sunrise and sunset, air quality when available, and the forecast returned by WeatherAPI.

[Open the GitHub Pages app](https://surajrawatdavstudent-creator.github.io/Suraj-Weather-App/) · [Screenshot gallery](Images/) · [Video walkthrough](Weather-App.mp4)

![Weather app screenshot](Images/Screenshot%202026-07-27%20103210.png)

## Try a city search

1. Open the GitHub Pages app or open [index.html](index.html) in a browser.
2. Enter a key from your [WeatherAPI account](https://www.weatherapi.com/) in the key field.
3. Search for a city. Pick a suggestion to distinguish places with the same name.

The app sends the key directly to WeatherAPI over HTTPS for requests from the current page. The app does not store the key, and reloading clears the field. Forecast length and air quality depend on the data available to your WeatherAPI plan.

## Source

[index.html](index.html) contains the HTML, CSS and JavaScript. It calls WeatherAPI’s city search and forecast endpoints from the browser.
