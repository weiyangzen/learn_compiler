# Research: sources/bpf-next/include/soc/at91/atmel-sfr.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/at91/atmel-sfr.h`
Defines Atmel SFR register offsets and field macros for DDR/EBI config, OHCI interrupt config/status, UTMI trim/swap, light sleep, I2S clock select, and write protection. Important helpers include `AT91_SFR_CCFG_EBI_CSA(cs, val)`, multiple `BIT()`/`GENMASK()` field definitions, and `AT91_OHCIICR_USB_SUSPEND`.

Integration role is centralized raw SFR programming used by multiple subsystems. Risks are register aliasing (`AT91_SFR_DDRCFG` and `AT91_SFR_CCFG_EBICSA` both at `0x04`) and SoC-specific interpretation of shared offsets. Study note: callers must know which chip variant is behind the syscon/regmap.
