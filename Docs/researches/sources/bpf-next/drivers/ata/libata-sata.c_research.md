# Research: sources/bpf-next/drivers/ata/libata-sata.c

Source group: `group-001044-e07ece2b198f`
Grouped report: `Docs/researches/groups/group-001044-e07ece2b198f_research.md`

## `sources/bpf-next/drivers/ata/libata-sata.c`
Purpose: SATA-specific helper layer for SCR access, FIS conversion, PHY debounce/resume/hardreset, link power management, queue-depth and NCQ sysfs controls, async notification, and NCQ error-log parsing.

- Important symbols/configuration: debounce timing arrays (`sata_deb_timing_*`), SCR accessors (`sata_scr_valid/read/write/write_flush`), FIS converters (`ata_tf_to_fis`, `ata_tf_from_fis`), PHY/link helpers (`sata_link_debounce`, `sata_link_resume`, `sata_link_hardreset`, `sata_std_hardreset`), LPM helpers (`sata_link_scr_lpm`, `sata_lpm_ignore_phy_events`, sysfs `link_power_management_*`), speed limiting (`sata_set_spd`, `sata_down_spd_limit`), NCQ helpers (`ata_eh_read_log_10h`, `ata_eh_analyze_ncq_error`, `ata_eh_get_ncq_success_sense`), queue/sysfs helpers (`ata_change_queue_depth`, `ata_ncq_prio_*`, `em_message`, `sw_activity`), exported `sata_port_ops`.
- Dependencies: libata core/device state, PMP SCR backends from `libata-pmp.c`, EH/autopsy flow from `libata-eh.c`, SCSI sysfs and queue-depth APIs, ATA log-page readers and sense helpers from core.
- Integration role: provides the SATA half of the generic libata abstraction. `libata-eh.c` relies on this file for link reset/LPM/speed-management and NCQ fault interpretation; PMP code relies on its SCR/LPM primitives.
- Risks: hardware-facing register logic has many controller-specific failure modes (`-EAGAIN` for follow-up SRST, `-EPIPE` to trigger speed down, optional SCR availability); LPM policy changes can suppress/ignore PHY events and interact with hotplug; queue-depth changes toggle NCQ state in device flags and depend on actual IDENTIFY-reported depth.
- Study notes: three key clusters are worth separating mentally: transport primitives (SCR/FIS/reset), power management/sysfs surface, and NCQ diagnostics. `ata_eh_analyze_ncq_error()` is especially important because it maps one device-level NCQ failure onto one offending QC while marking others for retry.
