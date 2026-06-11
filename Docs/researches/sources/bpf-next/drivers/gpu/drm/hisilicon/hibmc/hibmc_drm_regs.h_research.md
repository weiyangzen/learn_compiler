# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_regs.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_regs.h`
- Purpose: register/bitfield definitions for the Hibmc display engine, power management, interrupts, PLLs, and CRT timing blocks.
- Important symbols/config: `HIBMC_FIELD(field, value)` helper packs values with corresponding `_MASK`; includes fixed PLL programming words for common pixel clocks.
- Dependencies: basic shift/mask macros only.
- Integration role: hardware contract for DE, VGA DAC enable, vblank control, and power/current gate programming.
- Risks/study notes: register set mixes generic bitfield builders with precomputed PLL magic values; understanding clock behavior needs both these constants and the programming sequence in `hibmc_drm_de.c`.
