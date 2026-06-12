# Research: sources/coccinelle/bundles/parmap/parmap/example/mandels_sdl.ml

## Purpose
Alternative Mandelbrot demo using SDL instead of the Graphics module, showcasing Parmap in an interactive graphical workload with adjustable core count and chunk size.

## Important APIs/Data Structures
- Runtime knobs `ncores` and `chunksize` come from command-line arguments.
- `pixel` computes colors for one row, `tasks` enumerates rows.
- SDL surfaces `screen`, `shadowh`, `shadowv`, `whiteh`, and `whitev` implement drawing and rubber-band selection.
- `border` abstracts save/draw/restore/update behavior for selection rectangles.

## Control Flow
Startup initializes SDL and optional parallelism parameters. `compute` chooses sequential mapping or `Parmap.parmap` depending on `ncores`, `redraw` blits the full image, and an event loop handles keyboard commands plus mouse-drag zoom rectangles.

## Dependencies
Uses `Parmap`, `Unix`, `Graphics` color constants, and the `sdl` bindings (`Sdlvideo`, `Sdlevent`, `Sdlkey`).

## Integration Points
Demonstrates how Parmap fits into an event-driven rendering loop without extra helper processes, and how chunking/load balancing can be surfaced to end users.

## Risks
The event loop and SDL surface handling are imperative and lightly guarded, so invalid states or library differences can show up as runtime failures. Performance comparisons are noisy because the same process also handles UI duties.

## Test/Build Signals
The example is validated manually by starting it, optionally passing `ncores` and `chunksize`, and confirming redraw/zoom/dump behavior while timing output remains sensible.
