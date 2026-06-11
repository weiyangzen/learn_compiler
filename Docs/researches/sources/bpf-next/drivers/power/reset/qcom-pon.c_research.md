# Research: sources/bpf-next/drivers/power/reset/qcom-pon.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/qcom-pon.c`
Purpose: Qualcomm PMIC PON driver for reboot-reason/mode storage and child population.

Important symbols/config: reboot-mode write updates `PON_SOFT_RB_SPARE` bits using a per-generation `reason_shift` from OF match data; compatibles distinguish Gen1/Gen2 layout or “no reason” mode. Probe also calls `devm_of_platform_populate()` for child devices.

Dependencies/integration: parent regmap from the PMIC MFD, reboot-mode core, and child platform population.

Risks/study notes: this is not the actual reboot/poweroff path; it only programs the reason bits. The writable bit range depends on the selected generation shift.
