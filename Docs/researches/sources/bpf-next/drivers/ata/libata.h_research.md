# Research: sources/bpf-next/drivers/ata/libata.h

Source group: `group-001045-d636ee36b559`
Grouped report: `Docs/researches/groups/group-001045-d636ee36b559_research.md`

## `sources/bpf-next/drivers/ata/libata.h`
- Purpose: internal libata header exposing core constants, feature gates, externs, and cross-file APIs for the visible subset.
- Important symbols/configuration: driver identity constants `DRV_NAME`, `DRV_VERSION`, internal enums like `ATA_READID_POSTRESET` and `ATA_DNXFER_*`, global knobs `atapi_passthru16`, `libata_fua`, `libata_noacpi`, `libata_allow_tpm`, and many cross-module function declarations. Small inline helpers include `ata_sstatus_online()`, `ata_dev_is_zac()`, and `ata_port_eh_scheduled()`. Conditional sections provide stubs or declarations for ACPI, SATA host support, PMP, SFF, and ZPODD.
- Dependencies: includes kernel/libata public headers and ties together functions implemented across libata core, EH, SCSI, SFF, PMP, ACPI, and ZPODD source files.
- Integration role: this is the internal contract surface for the libata subsystem. The visible `.c` files in this manifest depend on it for feature flags, object helpers, and inter-module call declarations.
- Risks: compile-time configuration changes meaningfully alter behavior through stubs, especially for ACPI, PMP, SFF, and ZPODD paths. Because many helpers are only declared here, understanding a call site often requires checking whether the real implementation or a stub is active.
- Study notes: for this subset, the most relevant declarations are the SCSI queueing/EH hooks, `ata_build_rw_tf()`, `ata_exec_internal()`, ACPI bind/manage helpers, SFF init helpers, and the feature-gated ZPODD interface.
