# Holiday Hustle

The holiday edition of Glyph corral: a block-pushing trap-the-beast game. A bearded hero in a red toque shoves snow and ice in eight directions to pen in polar bears.

- Live: https://holidayhustle.jontoews.com (GitHub Pages from swoonjet/holidayhustle `main`; every push goes live in about a minute)
- Artifact: https://claude.ai/artifact/DEqnkj5omk7vLAohTL66SX (public). Keep the artifact and `index.html` in step.
- DNS: CNAME `holidayhustle` → `swoonjet.github.io` in the jontoews.com Cloudflare zone, DNS only.
- The whole game is `index.html`. Keep `CNAME` and `.nojekyll`.
- `history/artifact-1798052797/index.html`: the artifact as it was before the 2026-12-23 fixes.

## Log
- 2026-12-23: hosted at holidayhustle.jontoews.com. (A Glickarden copy was put here by mistake first; replaced the same day. Glickarden itself was never changed.)
- 2026-12-23: bears penned together are caught together. Before, a bear only counted as caught with all eight neighbours solid, so a neighbouring bear kept both free. A shared pen pays 25 × the group size per bear.
- 2026-12-23: never stuck. Respawn picks the farthest free cell from the bears that also has at least three ways out (before, it could pick a sealed pocket). When the hero has no legal move for about a second, a "Dig out · Space" button appears: he tunnels under the snow and pops up on safe open ground, with no life lost. Tested in Chrome.
