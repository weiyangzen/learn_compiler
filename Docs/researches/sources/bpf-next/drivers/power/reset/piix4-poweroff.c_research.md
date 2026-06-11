# Research: sources/bpf-next/drivers/power/reset/piix4-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/piix4-poweroff.c`
Purpose: Intel PIIX4 soft-off driver for systems like Malta using ACPI-style PM IO space plus a PCI special cycle.

Important symbols/config: global `pm_dev`/`io_offset`; handler clears `PMSTS_PWRBTN_STS`, programs `PMCNTRL` with S5 + `SUS_EN`, waits 10 ms, then issues `PIIX4_SUSPEND_MAGIC` as a PCI special cycle on device 1f.7. Probe binds PCI function `82371AB_3` and assigns `pm_power_off`.

Dependencies/integration: PCI resource request, legacy port IO, and global `pm_power_off`.

Risks/study notes: very chipset-specific and single-instance; success depends on exact southbridge behavior after the special cycle.
