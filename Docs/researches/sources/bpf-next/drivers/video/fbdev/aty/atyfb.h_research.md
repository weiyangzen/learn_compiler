# Research: sources/bpf-next/drivers/video/fbdev/aty/atyfb.h

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/atyfb.h`
- Purpose: shared core definitions for the Mach64 `atyfb` family, including hardware state structs, feature flags, register accessors, DAC/PLL interfaces, and acceleration helpers.
- Key symbols: `struct atyfb_par`, `struct crtc`, `struct pll_info`, `union aty_pll`, feature bits `M64F_*`, MMIO helpers `aty_ld/st_*`, ops tables `aty_dac_ops` and `aty_pll_ops`, and wait helpers for FIFO/idle.
- Dependencies/integration: included by Mach64 source files referenced by `aty/Makefile`; heavily conditional on `CONFIG_FB_ATY_GENERIC_LCD`, `CONFIG_ATARI`, and `__sparc__`.
- Risks/study notes: large shared struct is effectively an internal ABI across multiple compilation units; the “block 1” register index hack and busy-wait helpers are subtle and hardware-specific.
