# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_hw.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_hw.h`
- Purpose: ENETC4-specific hardware register map and bitfield definitions, complementing the older `enetc_hw.h`.
- Important symbols: vendor/device IDs, SI/port/MAC register offsets, bit masks like `ECAPR*`, `PSIPMMR_*`, `PM_CMD_CFG_*`, `PM_SINGLE_STEP_*`, LSO flag-mask registers, pseudo-MAC counters, and interface-mode definitions.
- Dependencies: generic bit helpers like `BIT`, `GENMASK`, `FIELD_PREP`; included by `enetc.h`.
- Integration role: hardware ABI description used by core code and ENETC4-specific features such as LSO flag masking, debugfs MAC filter inspection, pseudo-MAC handling, and one-step timestamp register programming.
- Risks: register definitions are effectively hardware ABI; incorrect masks or offsets would corrupt device programming. This file mixes capability, configuration, statistics, and pseudo-MAC register blocks, so careful scoping matters during review.
- Study notes: use this alongside call sites in `enetc.c` and ENETC4-specific files; focus first on the registers actually referenced in the provided sources.
