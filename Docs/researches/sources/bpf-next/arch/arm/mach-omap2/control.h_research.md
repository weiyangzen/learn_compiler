# Research: sources/bpf-next/arch/arm/mach-omap2/control.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/control.h`
- Purpose: register offsets, bitfields, scratchpad addresses, and control-module function prototypes shared across mach-omap2 code.
- Important symbols: `OMAP2/3/4/AM33XX_*CONTROL_*` offsets, `OMAP343X_CONTROL_DEBOBS(i)` packed-index macro, DSI/CAMERA pad bitfields, scratchpad base/offset macros, and `OMAP3_CONTROL_OMAP_STATUS` feature bits.
- Dependencies: base-address macros from `am33xx.h` and mapping helpers from `iomap.h`.
- Integration role: this is the ABI contract for `control.c`, SoC identification in `id.c`, display pad programming, PM scratchpad handling, and restart code.
- Risks/study notes: many offsets are generation-specific despite similar names; callers must know which SoC family they are on. Header mixes address, register, and feature definitions, so semantic boundaries are loose.
