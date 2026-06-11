# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc.c`
Purpose: Main DISPC hardware driver for register programming, overlay setup, scaling, clocking, runtime PM context save/restore, and component binding.

Important symbols/configuration: `struct dispc_features` captures SoC-specific limits/quirks and scaling algorithms; `dispc_get_features()` selects one by `omapdss_get_version()`. Global `dispc` stores MMIO base, IRQ state, FIFO sizes/assignments, context snapshot, feature table, runtime clocks, and optional `syscon-pol` regmap. Core exported APIs include manager control (`dispc_mgr_*`), overlay setup/control (`dispc_ovl_*`), irq register access, clock/divider helpers, and runtime PM wrappers.

Dependencies: Broadly depends on DSS feature queries, PLL helpers, component framework, runtime PM, regmap/syscon, OF, and the register layout macros in `dispc.h`. Scaling uses coefficient tables from `dispc_coefs.c`.

Integration role: This is the hardware-facing heart of OMAP DSS. Higher layers feed it validated overlay/manager state; it translates that into register programming, timing setup, pixel pipeline scaling, rotation, color conversion, FIFO thresholds, and output enable/disable.

Risks: Very high complexity and hardware coupling. Many paths use `BUG()`/`WARN_ON()` for impossible states, so API misuse can be fatal. Scaling/rotation logic mixes SoC feature gates, format-specific rules, interlace handling, and memory layout math; this is a prime area for subtle regressions. Runtime resume detects lost context indirectly via load-mode reset state, so context assumptions matter.

Study notes: Break study into four parts: feature table selection, manager register programming, overlay setup/scaling math, and runtime PM/context restore. The scaling helpers and rotation offset calculators are the densest logic in the file.
