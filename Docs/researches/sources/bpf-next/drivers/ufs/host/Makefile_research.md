# Research: sources/bpf-next/drivers/ufs/host/Makefile

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/Makefile`
- Purpose: maps Kconfig symbols to compiled objects for the UFS host subtree.
- Important symbols: generic glue is `ufshcd-pci.o` and `ufshcd-pltfrm.o`; Synopsys test-chip targets reuse shared `ufshcd-dwc.o` and `tc-dwc-g210.o`; AMD Versal2 also reuses `ufshcd-dwc.o`.
- Dependencies/integration: shows which drivers are composite builds versus single-object glue layers. Cadence, QCOM, Exynos, HiSilicon, MediaTek, Renesas, Rockchip, Spreadtrum, TI, and AMD each attach as separate modules/objects behind their Kconfig.
- Risks: shared object reuse means behavior changes in `ufshcd-dwc.o` or `tc-dwc-g210.o` affect multiple targets; build issues can surface from duplicate symbol expectations if this list drifts from Kconfig.
- Study notes: this file is the fastest way to see which implementations are “real” cores versus thin wrappers.
