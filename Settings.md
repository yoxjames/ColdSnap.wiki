Cold Snap already has default settings in place to make sure that you can be alerted if any of your outdoor plants are in danger without having to do any setup. If you want, you can customize the settings here.

## Threshold

This sets the minimum temperature that you will be alerted about through the [Cold Alarm Time](https://github.com/yoxjames/ColdSnap/wiki/Settings#cold-alarm-time). The default threshold is 32°F or 0°C.

## Weather Data Fuzz

Weather can be more unpredictable in some areas and plants can be sensitive to cold temperature, so the Weather Data Fuzz allows you to build in room for error. Selecting to use Weather Data Fuzz will add the number you choose to the minimum Threshold and plant's minimum temperature automatically. For example, if your Threshold is 32°F or 0°C with a 5°F or 5°C fuzz, you will receive an alert from the Cold Alarm time when the low temperature is 37°F or 5°C or below. This defaults to no fuzz, at 0°F or 0°C. No more than 10° of fuzziness can be added.

## Temperature Scale

Select either °F or °C to see all temperature results in Fahrenheit or Celsius, respectively. The default is °F.

## Location String

If the location in the home page header doesn't match your exact location, you can edit the string to reflect this. Editing the string only changes the name of the location; it does not change your GPS coordinates.

## Cold Alarm Time

Cold Snap will send an alert once a day when the low temperature is either below the [Threshold](https://github.com/yoxjames/ColdSnap/wiki/Settings#threshold) or below a plant's minimum temperature. The time you select is the time you will receive the alert, if applicable.