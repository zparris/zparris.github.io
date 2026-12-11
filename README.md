# Lever's website

The pages behind <https://zparris.github.io/lever/>:

- `lever/` is the game's home page.
- `lever/how-to-play/` gives the rules in the game's own words and works through one puzzle.
- `lever/questions/` answers what players ask about cost, adverts and what the game collects.
- `lever/privacy/` is the privacy policy.

They are copied here from the game's own repository. A change made here is overwritten by the next copy.

## For crawlers and link previews

- `robots.txt` lets every crawler read every page and names the sitemap.
- `sitemap.xml` lists each page a search engine should index, once. The page at the top of the site only sends its reader on to `lever/`, so it is left out.
- `lever/social.png` is the image a message shows beside a link to the site. A script in the game's repository draws it at 1200 × 630 from the shapes and colours of the store listing's images. Nobody edits it by hand.
- `lever/shots/` holds the three screenshots on the home page. The same script writes them from captures of the running game, at half their size. Nobody edits them by hand.
- Each page's head carries a canonical link and the tags a link preview reads. Its title and its description are its own: no two pages share one.

## Addresses

The site loads only its own files. It runs no scripts. A page names its images, its stylesheet and its icon by relative address. It links to the site's other pages the same way.

A full address sits in a link to another site, in a page's canonical link and preview tags, in `sitemap.xml` and in `robots.txt`. It sits nowhere else.

A check in the game's repository holds the site to all of this before each copy. It also stops any file larger than 300 KB.

## What the pages say

The same check holds the pages to the game. The rules on the How to play page are the text of the game's own How to play screen, and the check compares the two. A number such as the count of puzzles is tied to the line of the game's source that makes it true, so a change there sends someone back to the page. Only the home page says where to get the game.

## Search engine verification

The file Google or Bing asks for as proof of who runs the site goes at the top, beside `index.html`: `google` and a code, ending `.html`, or `BingSiteAuth.xml`. It is added in the game's repository like any other file. One added only here would be deleted by the next copy, and the verification would lapse.
