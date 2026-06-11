# Research: sources/bpf-next/drivers/soc/fsl/Kconfig

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/Kconfig`
- Purpose: top-level Kconfig menu for NXP/Freescale QorIQ SoC drivers and DPAA-related subsystems.
- Important symbols/config: `FSL_GUTS`, `FSL_MC_DPIO`, `DPAA2_CONSOLE`, and `FSL_RCPM`; also sources `qbman/Kconfig` and `qe/Kconfig`.
- Dependencies/integration: `FSL_MC_DPIO` selects `SOC_BUS`, `FSL_GUTS`, `DIMLIB`; `DPAA2_CONSOLE` is OF/LayerScape-oriented; `FSL_RCPM` is ARM/ARM64 sleep support.
- Risks: `FSL_GUTS` is a hidden bool selected by other features, so it may be enabled indirectly.
