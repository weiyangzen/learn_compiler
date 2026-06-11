# Research: sources/bpf-next/include/linux/clk/at91_pmc.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/clk/at91_pmc.h`
- Purpose: register and bitfield definitions for the Atmel/Microchip AT91 PMC block across several SoC generations.
- Important symbols/configuration: large set of offsets (`AT91_PMC_SCER`, `AT91_PMC_MCKR`, `AT91_PMC_PCR`, `AT91_PMC_AUDIO_PLL*`, etc.) and bit macros for PLLs, master clock selection/prescalers, USB, programmable clocks, interrupt/status, write-protect, and newer PMC v2/SAMA7G5 fields.
- Dependencies: only `<linux/bits.h>`. It is a pure MMIO description header for provider/SoC code.
- Integration role: used by AT91 clock drivers to encode register programming without open-coded constants. The mix of old/new generations in one header suggests shared driver code with runtime/compile-time SoC differentiation.
- Risks: many symbols reuse offsets for different chip families; some bits are family-specific despite sharing names; incorrect SoC matching would program wrong registers. This header is register-ABI critical.
- Study notes: treat it as a hardware map, not an algorithm. The comments marking `[some SAM9 only]`, `[SAMA7G5 only]`, etc. are the key to understanding safe usage.
