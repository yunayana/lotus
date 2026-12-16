# Lotus

A 3D lotus made of about 450,000 points. It gathers itself out of a cloud of particles, then keeps gently breathing. Plain WebGL in a single HTML file, with no libraries and no build step.

**[Live demo](https://yunayana.github.io/lotus/)**

![Particles gathering into three pink lotus flowers and two leaves](assets/preview.webp)

## Controls

| Action | Result |
| --- | --- |
| Move the mouse | Tilt the scene |
| Click | Scatter the points and assemble the flower again |
| Space | Pause / resume |

Add `?intro=1` to the URL to skip the opening animation.

## Run locally

Download `index.html` and open it in any browser with WebGL. No server needed.

## How it works

- **Shapes are math, not models.** Each petal is a curved surface `pos(u, v)`: a bent spine, a width profile, and edges that curl inward. The leaves, stems and seed pod are built from formulas too.
- **Points are placed once, on the CPU.** Random samples on every surface get a colour and simple directional lighting, then go to the GPU in one upload.
- **Motion lives in the vertex shader.** The breathing, the fluttering hairs and the opening animation are computed per point on the GPU.
- **The flower is always the same.** A seeded random generator gives an identical lotus on every visit.

## Make it yours

Everything is in `index.html`:

| What | Where |
| --- | --- |
| A different random flower | `_s = 777` |
| Petal colours | `COL` |
| Petal count, size and curl | `PRESET` in `addLotus` |
| Point density (lower it for weak GPUs) | `n` in the `addLotus` calls in `buildScene` |
| Flower and leaf positions | `buildScene` |

Code comments are in Ukrainian.

## License

[MIT](LICENSE)
