<div align="center">

<img src="icon.png" width="112" alt="Maps icon">

# Maps for Android

**Find a place, get there by car, on foot, by bike or by transit. No account, no key, no ads.**

![Android 9+](https://img.shields.io/badge/Android-9%2B-3ddc84)
![Kotlin + Compose](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff)
![OpenStreetMap](https://img.shields.io/badge/map-OpenStreetMap-7ebc6f)

### [Download Maps](https://github.com/voidrlm/android-apps/releases/download/maps/maps-release.apk)

[What it does](#what-it-does) · [Install](#install) · [Update](#update) · [Privacy](#privacy) · [Where it all comes from](#where-it-all-comes-from)

<img src="map.webp" width="250" alt="The map in 3D with buildings, signs and theatres around the blue dot">
&nbsp;
<img src="transit.webp" width="250" alt="Transit trips from Boylston to Kendall/MIT, the shortest one first">
&nbsp;
<img src="guidance.webp" width="250" alt="Turn by turn guidance: keep left in 550 feet, the speed limit and the traffic lights ahead">

</div>

## What it does

- **Search** places, stations and addresses, with suggestions while you type.
- **Transit** with live times where the operator shares them. The shortest trip leaving soon is on top. Trips no one
  would take, such as riding to the end of the line and back to save a change, are left out.
- **Follow a trip**: when to leave, where to get off, how many stops are left, and a word when your stop is next. It
  goes by where you are, so it keeps up when you are early and ends when you arrive.
- **Turn by turn** by car, on foot or by bike, spoken aloud: lanes, exits, speed limits, traffic lights and stop
  signs on the way, and a new route when you leave the old one.
- **Departures** around you or around any stop.
- **A map that stands up**: buildings at their heights, signs and lights, light and dark with your phone.
- **Updates itself**: Maps finds a newer version and installs it when you say so.
- **Widget** for the Home Screen, with your stops or the trip you are on.

<table>
<tr>
<td width="33%" valign="top"><img src="trip.webp" alt="A trip opened: the C tram to Park Street, then the Red Line"><br><sub>A trip, stretch by stretch.</sub></td>
<td width="33%" valign="top"><img src="drive.webp" alt="Driving routes with their times and distances"><br><sub>Routes by car, with the other ways.</sub></td>
<td width="33%" valign="top"><img src="notification.webp" alt="The live notification: keep left to take Charles Street in 550 feet"><br><sub>The live notification, so you don't need the app open.</sub></td>
</tr>
</table>

## Install

1. On your phone, open the [download](https://github.com/voidrlm/android-apps/releases/download/maps/maps-release.apk).
2. Open the file. If Android stops you, allow your browser to install apps and go back.
3. Press Install.

It needs Android 9 or later on a 64-bit ARM phone, which nearly every phone is. It is not on Google Play.

## Update

Pull the search panel up, open the menu beside the search field and look for the update line. Maps looks for a newer version, downloads it and lets
Android ask you before it goes in. Your places and settings stay.

## Privacy

Your places, settings and searches stay on the phone. There is no account and no tracking. To answer you, Maps sends
what you search for, or the two ends of your route, to the open services below, without a name or an id.

## Where it all comes from

- Map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, drawn by [OpenFreeMap](https://openfreemap.org)
  with [MapLibre](https://maplibre.org)
- Search: [Photon](https://photon.komoot.io), [Nominatim](https://nominatim.org) and the US Census geocoder
- Transit: [Transitous](https://transitous.org), run by volunteers
- Routes: [Valhalla](https://valhalla.github.io/valhalla/) on the servers of [FOSSGIS](https://www.fossgis.de)

Driving times are for a clear road, as there is no live traffic. Check transit times before you rely on them.

[All apps](../README.md)
