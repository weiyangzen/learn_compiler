# Research: sources/bpf-next/drivers/thermal/renesas/Kconfig

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/renesas/Kconfig`
- Purpose: Kconfig entries for Renesas thermal drivers across R-Car and RZ families.
- Important symbols/configuration: `RCAR_THERMAL`, `RCAR_GEN3_THERMAL`, `RZG2L_THERMAL`, `RZG3E_THERMAL`, `RZG3S_THERMAL` and their architecture/OF/IIO/ADC dependencies.
- Dependencies/integration: gate build selection for the Renesas thermal objects in the sibling `Makefile`.
- Risks/study notes: `RZG3S_THERMAL` is much more constrained than the others because it depends on `ARCH_R9A08G045`, `IIO`, and `RZG2L_ADC`.
