# Research: sources/bpf-next/sound/arm/pxa2xx-ac97-lib.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/arm/pxa2xx-ac97-lib.c`
- Purpose: shared PXA AC97 controller library handling register read/write transactions, reset sequences, IRQ completion signaling, and controller probe/remove.
- Important symbols/config: global singleton state includes `ac97_reg_base`, clocks, reset GPIO, waitqueue, and `gsr_bits`; `pxa2xx_ac97_read()`/`write()` perform synchronous register cycles; `pxa2xx_ac97_try_warm_reset()`/`try_cold_reset()` dispatch to SoC-specific reset routines for PXA25x/27x/3xx.
- Dependencies/integration: depends on PXA CPU identification helpers, platform resources, clocks, GPIO, and AC97 register offsets from `pxa2xx-ac97-regs.h`; exported symbols are meant for other PXA audio drivers outside the visible subset.
- Risks/study notes: the implementation is effectively singleton/global, so it does not appear suitable for multiple independent AC97 controller instances; reset/read timing is hardware-bug-driven and jiffy-based waits are short, making marginal timing failures plausible on stressed systems.
