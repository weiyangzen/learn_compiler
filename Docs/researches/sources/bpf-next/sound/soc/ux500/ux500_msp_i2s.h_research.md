# Research: sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.h

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/ux500/ux500_msp_i2s.h`
- Purpose: hardware register definitions, bit macros, protocol enums, and configuration structs for the Ux500 MSP controller.
- Important symbols: MMIO offsets (`MSP_GCR`, `MSP_TCF`, `MSP_RCF`, `MSP_SRG`, etc.), bitfield helpers, protocol/clock/data enums, `struct msp_protdesc`, `struct msp_multichannel_config`, `struct ux500_msp_config`, and `struct ux500_msp`.
- Dependencies/integration: foundational header for both DAI policy and low-level programming.
- Risks: dense macro-heavy bit packing can hide mistakes; multiple enums overlap semantically (`msp_direction` and `i2s_direction_t`) which increases confusion.
- Study notes: this file is the best reference for interpreting the many shifts/masks used in `ux500_msp_i2s.c`.
