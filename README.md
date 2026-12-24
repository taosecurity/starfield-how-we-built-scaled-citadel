# How We Built Visit the Scaled Citadel

This page tells how one large Starfield mod was built by a modder and an AI agent with the public modding tools. Visit the Scaled Citadel copies all five levels of the Scaled Citadel from Shattered Space so you can visit them before or after the story. The page covers the design choices, the bugs, the tests and the release, from the first request on 2026-11-15 to the release on 2026-12-08, with screenshots, level maps and the mistakes.

**View it here:** https://taosecurity.github.io/starfield-how-we-built-scaled-citadel/

For AI assistants: [AGENTS.md](AGENTS.md) describes the files in this repository.

## Example

Say you want to know why the lift to Pinnacle Park kept leaving the player inside an elevator car.

1. Open the page and choose "The Pinnacle Park lift" in the menu.
2. It lists each build that tried a fix, what it assumed and what happened.
3. A diagram then shows the cause in five steps: the test save kept an old position for the arrival marker.

## What's on the page

- **The method.** The build and test loop, the public modding tools that ran each step, and the rules the mod was built under.
- **The design.** How the builder copies five levels, and why each feature works the way it does.
- **The maps.** Overhead maps of each level and a 3-D view of all five, drawn from the plugin's own data.
- **The story.** Day by day, with case studies of the hidden door, the doors to nowhere, the vanishing note, the Pinnacle Park lift and other bugs.
- **For the skeptic.** What the AI got wrong and who caught it, what only the human could do, and how the claims were checked.
- **Doing this yourself.** The steps that paid off, with links to each tool.

What's new: see the top of the [live page](https://taosecurity.github.io/starfield-how-we-built-scaled-citadel/).

## About the pictures

The screenshots are Richard's, taken in the game while testing. Console lines and one message from another test mod are covered with gray boxes. The maps are drawn from the mod's own build data.

## Found a mistake?

Open an issue: https://github.com/taosecurity/starfield-how-we-built-scaled-citadel/issues

## Credits and license

Richard Bejtlich of [Richard Presents Starfield Essentials](https://www.youtube.com/@RichardBejtlich) made this page with Claude, Anthropic's AI model. More Starfield tools and references are on the [Richard Presents Development Hub](https://taosecurity.github.io/). The mod is on [Nexus Mods](https://www.nexusmods.com/starfield/mods/19072), and its source is at [github.com/taosecurity/VisitTheScaledCitadel](https://github.com/taosecurity/VisitTheScaledCitadel).

This is an unofficial page, not made or endorsed by Bethesda. Starfield is a trademark of ZeniMax Media.

The page is `index.html`, with its images in `img/`, its styles and scripts in `assets/`, and no external dependencies. Its code (layout and menu) is under the MIT license; see [LICENSE](LICENSE). Starfield and its names, text and data belong to their owners.
