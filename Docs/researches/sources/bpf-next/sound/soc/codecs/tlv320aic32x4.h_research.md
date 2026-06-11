# Research: sources/bpf-next/sound/soc/codecs/tlv320aic32x4.h

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4.h`
- Purpose: shared register/mask/type header for the AIC32x4 core, bus glue, and clock code.
- Important symbols: `enum aic32x4_type`, register map macros (`AIC32X4_REG`, `AIC32X4_*`), clock-related masks/shifts, power/micbias constants, divider limits, and exported function prototypes.
- Dependencies/integration: this is the ABI layer between transport files, core driver, and clock driver; register/page numbering mirrors the datasheet’s decimal page/register scheme.
- Risks: variant-specific registers are mixed into one namespace (`TAS2505_*` alongside AIC32x4); callers must gate usage by `type`; small naming inconsistencies like `AIC32x4_MICBIAS_MASK` and `AIC32X4_PLL_CLKIN_BCKL` are easy to trip over during maintenance.
- Study notes: `AIC32X4_DIV_MAX` plus `AIC32X4_DIV_MASK` implies the hardware’s special zero encoding for maximum divisor.
