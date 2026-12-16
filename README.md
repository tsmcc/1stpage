# 1stpage

A simple, customizable browser start page contained in a single HTML file. Organize your bookmarks into sections, customize your layout and appearance, and take your settings with you across browsers and machines.

No account, installation, or server required for desktop use.

**[Download 1stpage](https://github.com/tsmcc/1stpage/releases/latest/download/my1stPage.html)**

If you're interested in the background of the project, I wrote about [why I built 1stpage](https://tsmccallum.com/posts/1stpage/).

## Organize your bookmarks

Select the **pencil** to enter Edit mode.

- **Bookmarks.** Choose **Add site** in a section and enter a title and web address. Use the pencil on a tile to edit it, or the red **×** to remove it. Drag the tile by its six-dot grip to reorder it or move it into another section.
- **Sections.** Click a heading to rename it. Use the **+** beside a heading to insert a section above it, or **Add section** at the bottom to append one. Drag the section grip to reorder sections. The red **×** removes the section and its bookmarks.
- **Import.** Use the upload icon in Edit mode to bring in a browser’s HTML bookmark export. Review the import before applying it.

![Adding a bookmark, dragging it to another section, and inserting a section in 1stpage](themescroll/1stpage-edit.gif)

### Finding site icons

1stpage aggressively looks for icons automatically. If the first one it finds is tiny, it looks further for sharper artwork, including vector icons where available. It keeps a good icon when a later lookup comes back with a weaker one.

If a tile still shows an initial, try **Refresh site icon** in its editor or **Resolve missing icons** in the edit toolbar. You can also supply an image URL or import an icon file for a bookmark.

## Find a bookmark or search the web

Type in the search bar to filter bookmarks as you go. You can match a bookmark’s title, its domain, or its section. For example, `amazon` finds **Amazon.com** by title and **Kindle** by its address.

Press **↓** to select the first match, **←** or **→** to move within a section, and **↑** or **↓** to move between sections. Press **Enter** to open the selected bookmark, or **Esc** to clear the filter. When no bookmark is selected, **Enter** searches the web. The **Search** button always sends the query to the search engine you’ve selected, even if there are bookmark matches.

![Typing amazon filters bookmarks and the Down arrow moves from Amazon.com to Kindle](themescroll/1stpage-search.gif)

## Make it your own

Open **Edit → Page settings** to change the look and layout. Start with a preset theme, follow your system’s appearance, or choose your own colors. Pick a background pattern or supply an image URL. Use JetBrains Mono, choose another font preset, or supply separate font URLs for the title and body.

![The 1stpage theme presets shown in sequence](themescroll/1stpage-themes.gif)

Keep every section visible in **List**, or give each section its own **Tab**. Choose a centered or wide layout, and make the header large or compact. Rename the page, use your own header icon, or hide the title, icon, search bar, and footer attribution individually. You can also choose which search engines appear in the dropdown.

![Switching from List to Tab, browsing sections, and returning to List](themescroll/1stpage-list-to-tab.gif)

## Download, edit, and save

1. Download [`my1stPage.html`](https://github.com/tsmcc/1stpage/releases/latest/download/my1stPage.html). Save it in a folder you’ll keep, then open the file in your browser. The sample bookmarks are there to try or replace.
2. Make your changes in **Edit**, then select **Done** to download the updated HTML.
3. Replace the original file with the download. If your browser adds a suffix such as `(1)`, rename the download back to `my1stPage.html` when you replace the original.
4. Choose **Reload file** or reload the original tab. **Saved file loaded** confirms the updated file is open.

If you keep the file in a synced folder, point each computer’s browser at its own local copy of that folder. The saved changes travel with the file once the folder syncs. If you host the file instead, select **Done** and then **Download update** after the page checks the hosted file. Upload the downloaded HTML to replace the hosted copy, then reload.

## Set it as your homepage or new tab

These steps are for desktop browsers. Open your saved file and copy its full `file://` address from the address bar. If you host your copy, use its HTTPS address. Test the setting by clicking **Home**, opening a fresh tab, or restarting the browser, depending on which option you changed.

| Browser | Home button or startup | New tabs |
| --- | --- | --- |
| **Brave** | In **Settings → Appearance**, enable **Show Home button** and enter your address. For startup, add it under **Get started**. | Under **Settings → Get started → New tab page shows**, choose **Homepage**. [Brave setup discussion](https://community.brave.app/t/new-tab-personal-url-settings/578684) |
| **Chrome** | In **Settings → Appearance**, turn on **Show Home button** and enter your address. For startup, use **On startup → Open a specific page or set of pages**. [Chrome Help](https://support.google.com/chrome/answer/95314) | Custom new-tab pages require an extension in a standard desktop setup. [Chrome Developers](https://developer.chrome.com/docs/extensions/develop/ui/override-chrome-pages) |
| **Edge** | In **Settings → Start, home, and new tabs**, enter your address under **Home button** or add it to the pages Edge opens on startup. [Microsoft Support](https://support.microsoft.com/en-us/edge/change-your-browser-home-page) | Standard desktop settings let you customize Edge’s own new-tab page. A custom address requires an extension or an applicable managed policy. [Microsoft Learn](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/newtabpagelocation) |
| **Firefox** | Under **Settings → Home** (or **Home and startup**), choose a custom address for new windows and enter your address. [Firefox Help](https://support.mozilla.org/en-US/kb/how-to-set-the-home-page) | Use an add-on for a custom new-tab address. Firefox’s built-in choices include Firefox Home and a blank page. [Firefox Help](https://support.mozilla.org/en-US/kb/customize-items-on-firefox-new-tab-page) |
| **Safari on Mac** | Under **Safari → Settings → General**, enter your address in **Homepage** or choose **Set to Current Page**. To open it in new windows, choose **Homepage** under **New windows open with**. | Set **New tabs open with** to **Homepage**. [Apple Support](https://support.apple.com/en-ie/guide/safari/ibrw1020/mac) |
| **Vivaldi** | Under **Settings → General → Startup → Homepage**, set your address. To open it at launch, set **Startup with** to **Homepage**. [Vivaldi Help](https://help.vivaldi.com/desktop/appearance-customization/starting-vivaldi/) | In **Settings → Tabs → New Tab Page**, choose **Homepage** or **Specific Page**. [Vivaldi Help](https://help.vivaldi.com/desktop/bookmarks-speed-dial/speed-dials/) |

I store 1stpage in different locations on my Windows and Linux machines. Brave synced the same homepage URL across both, so Linux tried to open the file at its Windows path. To make that URL work on Linux, I created a symbolic link pointing to the folder where I store 1stpage on Linux. The link survives reboots and works as soon as the folder is mounted. Replace `X` with your Windows drive letter, `windows-directory` with the folder name on that drive, and `/actual/linux/directory` with the folder’s full Linux path.

```bash
sudo mkdir -p '/X:'
sudo ln -sT '/actual/linux/directory' '/X:/windows-directory'
```

## Using 1stpage on mobile

Opening the HTML file directly on a phone isn’t supported yet. A file manager or cloud storage app may show a preview without running 1stpage. To use it on your phone, serve the same HTML file from a computer or home server and open its URL in your mobile browser.

- **Local web server.** Serve the file with a local web server. On the same network, open the server’s address on your phone, for example `http://192.168.1.10:8000/my1stPage.html`.
- **Tailscale Serve.** Serve the file directly on supported installations, or put Tailscale Serve in front of your local web server. Connect your phone to the same tailnet and open the HTTPS address Serve provides. [Tailscale Serve docs](https://tailscale.com/docs/features/tailscale-serve)

## License

1stpage is licensed under the [GNU General Public License v3.0](LICENSE). Site names and logos shown in bookmarks and demos belong to their respective owners.
