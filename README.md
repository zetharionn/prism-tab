<div align='center'>
    <img src='previews/icon.png' width='128' alt='prism tab icon'>
    <h1>prism tab</h1>
    <p>new tab page for the <a href='https://helium.computer'>helium</a> browser, built with helium's own ui kit, <a href='https://github.com/imputnet/helium-prism'>prism</a>.</p>
    <img src='previews/gifs/warp.gif' alt='opening a tab on the starfield: dropping out of hyperspace'>
</div>

## features

- **wallpapers.** prism's animated shimmer, a starfield with cursor parallax, a live sky that follows your city's weather and time of day, or your own pictures and gifs. blur and dim the picture, or let the page take its colors from it. whatever you prefer, obviously.
- **widgets.** most visited, recently closed, date, time, weather, quick answers for math and unit conversions. all on the new tab page.
- **!bangs.** `helium !gh`, `!cgpt make a billion dollars. no mistakes.`, with autocomplete from helium's own catalog. fast n cool, huh?
- **customization.** layout, effects, browser colors, animation speed, n much more. you're in control.
- **focus mode.** just the logo and search bar. kinda productive.

<table>
  <tr>
    <td width='50%'><b>wallpapers that flow into each other</b><br><img src='previews/gifs/wallpapers.gif' alt='switching between the starfield and the shimmer'></td>
    <td width='50%'><b>live sky for the weather</b><br><img src='previews/gifs/weather.gif' alt='the weather wallpaper going from clear to rain, snow, fog and night'></td>
  </tr>
  <tr>
    <td><b>!bangs with autocomplete</b><br><img src='previews/gifs/bangs.gif' alt='typing !y, picking youtube, then !g for github'></td>
    <td><b>tiles, one color, names</b><br><img src='previews/gifs/icons.gif' alt='icons on tiles, one color for all icons and names on or off'></td>
  </tr>
  <tr>
    <td><b>left, center or right</b><br><img src='previews/gifs/layout.gif' alt='moving the page to the left and right, then switching the logo text'></td>
    <td><b>focus mode</b><br><img src='previews/gifs/focus.gif' alt='weather details, then focus mode leaves only the search'></td>
  </tr>
  <tr>
    <td><b>your pictures, your colors</b><br><img src='previews/gifs/pictures.gif' alt='switching between three pictures, then the page takes its colors from the picture'></td>
    <td><b>speed, balanced or beauty</b><br><img src='previews/gifs/effects.gif' alt='the effects slider going from speed to beauty and back'></td>
  </tr>
</table>

## install

build from source:

```sh
cd helium-newtab
pnpm install
pnpm build
```

open `helium://extensions`, turn on **developer mode**, click **load unpacked** and pick `helium-newtab/dist`.

> [!NOTE]
> for **browser colors**, also turn on **allow access to file urls** in the extension's details. chromium doesn't give extensions the theme, so prism tab reads it from the browser's policy files.

## credits

- [shimmer-tab](https://github.com/dmitthedazed/shimmer-tab) - forked from
- [helium-prism](https://github.com/imputnet/helium-prism) - ui kit
- [helium-services](https://github.com/imputnet/helium-services) - bang catalog
- [helium-new-tab](https://github.com/exsesx/helium-new-tab) - bang resolver
- [helium-new-tab-by-errorzeros](https://github.com/errorzeros/helium-new-tab-by-errorzeros) - starfield
- [svgl](https://github.com/pheralb/svgl) - icons n logos
- [open-meteo](https://github.com/open-meteo/open-meteo) - weather
- [atmosphere](https://github.com/takustaqu/atmosphere) - sky renderer

## licenses

this repository is licensed under gpl-3.0. see [`license.md`](LICENSE.md).

third-party components included in this repository retain their original licenses. see [`licenses`](licenses).
