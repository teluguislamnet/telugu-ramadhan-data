# telugu-ramadhan-data

Content for the Telugu Ramadhan app (రమదాన్, `net.teluguislam.ramadhan`), served by GitHub Pages at
https://teluguislamnet.github.io/telugu-ramadhan-data/.

The source is the Ramadhan page on [teluguislam.net](https://teluguislam.net/). The app has a built-in copy and
downloads a newer one from here, so site updates reach it without a store release.

- `ramadhan/ramadhan-version.json` – `{version, size, sha256, format}`
- `ramadhan/ramadhan.json` – the content: home layout, sections and items

Made by `python3 tool/build_content.py --version N --publish` in the app repo. Raise the version for every
publish; the app only takes a higher version, checks size and sha256, and keeps its current copy on any error.
