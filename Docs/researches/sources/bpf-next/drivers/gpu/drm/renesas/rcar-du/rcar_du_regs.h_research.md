# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_regs.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_regs.h`
- Purpose: register map and bitfield definitions for the R-Car DU display block, including core control, timing generation, planes, capture, palettes, sync, dual-output routing, and color conversion.
- Important symbols: `DSYSR`/`DSMR`/`DSSR` for display control/status, `DIER`/`DSRCR` for interrupt enable/clear, `DPPR` for plane priority packing, `DEFR*` feature-enable “magic code” registers, `Pn*` and `APn*` families for plane/alpha-plane programming, and Gen3/SoC-specific blocks like `DPLLCR`, `DIDSR`, `DEFR10`.
- Dependencies/configuration: relies on generic kernel bit macros such as `BIT()`, and encodes SoC-generation quirks in macro families rather than runtime logic.
- Integration role: this header is the ABI layer between the DU driver and MMIO hardware; companion `.c` files use these constants to assemble register values without hardcoded literals.
- Risks: many macros assume valid caller inputs (`n`, `p`, shift ranges); wrong generation/register pairing or missing unlock code fields (`*_CODE`) would silently program invalid state.
- Study notes: useful to group by subsystem rather than read top-to-bottom; several macros encode alternate meanings for the same bit positions depending on generation, so call sites matter.
