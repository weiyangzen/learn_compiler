# Research: sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-infracfg.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-infracfg.h`
Purpose: MT6735 INFRACFG reset IDs. Important symbols: EMI/DRAMC/APXGPT/SCPSYS/PMIC/CLDMA/USBSIF/TRNG/GCE/M4U/CCIF resets. Dependencies: none. Integration: DTS reset-controller consumers use these values for the infracfg provider. Risks/study: names include both AO and PD variants, so block scope matters.
