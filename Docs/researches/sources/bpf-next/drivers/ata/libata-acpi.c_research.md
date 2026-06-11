# Research: sources/bpf-next/drivers/ata/libata-acpi.c

Source group: `group-001042-925168f34861`
Grouped report: `Docs/researches/groups/group-001042-925168f34861_research.md`

## `sources/bpf-next/drivers/ata/libata-acpi.c`
Purpose: ACPI support layer for libata, including ATA/port ACPI object binding, hotplug notification handling, ACPI timing methods (`_GTM`, `_STM`), taskfile execution from `_GTF`, SATA identify handoff via `_SDD`, ACPI-managed power state transitions, and resume-time ACPI reconfiguration.

Important symbols/configuration: module param `acpi_gtf_filter`; packed `_GTF` record `struct ata_acpi_gtf`; ACPI hotplug wrapper `struct ata_acpi_hotplug_context`; object-binding helpers `ata_acpi_bind_port()` / `ata_acpi_bind_dev()`; timing/mode helpers `ata_acpi_gtm()`, `ata_acpi_stm()`, `ata_acpi_gtm_xfermask()`, `ata_acpi_cbl_pata_type()`; taskfile execution path `ata_dev_get_GTF()` -> `ata_acpi_run_tf()` -> `ata_acpi_exec_tfs()`; lifecycle hooks `ata_acpi_on_resume()`, `ata_acpi_on_devcfg()`, `ata_acpi_on_disable()`, `ata_acpi_set_state()`.

Dependencies: ACPI core object evaluation and hotplug APIs, libata taskfile helpers and EH integration, PM/runtime PM, SCSI device presence for uevents, and ZPODD helpers in runtime suspend-state selection.

Integration role: the file maps libata devices/ports to ACPI namespace objects, listens for ACPI bay/device events and converts them into libata EH actions, restores or re-applies firmware timing/configuration on resume, and optionally replays firmware-supplied ATA commands from `_GTF` during device configuration. It also chooses ACPI D-states differently for SATA vs PATA and for runtime vs system PM.

Risks: ACPI-supplied taskfiles are only partially trusted, so filtering is critical; `_GTF` commands can change drive state and trigger IDENTIFY rereads; repeated ACPI failures permanently disable ACPI on a device (`ATA_DFLAG_ACPI_DISABLED`); SATA/PATA ACPI namespace binding rules differ and are easy to misread; runtime suspend policy for ATAPI depends on ZPODD state.

Study notes: the most important mental model is that ACPI here is advisory firmware policy layered on top of libata, not the primary transport driver. Focus on the failure-containment logic in `ata_acpi_on_devcfg()` and the filter rules in `ata_acpi_filter_tf()`, because they show exactly which firmware ATA commands Linux is willing to ignore or replay.
