# Research: sources/bpf-next/drivers/pmdomain/qcom/Makefile

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/qcom/Makefile`
Purpose: object list for Qualcomm PM-domain support.

Important symbols/configuration: `cpr.o`, `rpmpd.o`, `rpmhpd.o`.

Dependencies: corresponding Kconfig symbols `CONFIG_QCOM_CPR`, `CONFIG_QCOM_RPMPD`, `CONFIG_QCOM_RPMHPD`.

Integration role: minimal build glue tying Qualcomm PM-domain/voltage-domain drivers into the kernel.

Risks/study notes: no special per-object flags or architecture exceptions are present here, unlike the Mediatek `Makefile`, so complexity lives in the driver sources rather than the build rules.
