# Research: sources/bpf-next/drivers/pmdomain/qcom/Kconfig

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/qcom/Kconfig`
Purpose: Kconfig menu for Qualcomm PM-domain-related drivers.

Important symbols/configuration: `QCOM_CPR`, `QCOM_RPMHPD`, `QCOM_RPMPD`. CPR selects `PM_OPP` and `REGMAP`; RPM power-domain drivers expose performance-state-controlled voltage rails via RPM/RPMh.

Dependencies: QCOM platform support symbols like `QCOM_RPMH`, `QCOM_COMMAND_DB`, `QCOM_SMD_RPM`, OF, PM.

Integration role: build gating for Qualcomm-specific PM-domain objects in the local `Makefile`.

Risks/study notes: unlike the Mediatek section, this menu does not define a classic generic-power-domain controller here; it mostly gates voltage/performance-state backends.
