# Research: sources/bpf-next/drivers/phy/qualcomm/Makefile

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/Makefile`
- Purpose: object mapping for the Qualcomm/Atheros PHY subtree.
- Important symbols/configuration: each `obj-$(CONFIG_...)` line binds one Kconfig symbol to one or more objects; `PHY_QCOM_QMP_COMBO` is notable for building both `phy-qcom-qmp-combo.o` and `phy-qcom-qmp-usbc.o`.
- Dependencies/integration: this is the direct link layer between `qualcomm/Kconfig` selections and compiled driver objects.
- Risks/study notes: no local aggregation logic beyond Kbuild mapping. New or missing Kconfig symbols here immediately affect object inclusion; the file shows `phy-qcom-eusb2-repeater.o` is integrated as a first-class build target.
