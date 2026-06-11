# Research: sources/bpf-next/drivers/md/dm-audit.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-audit.c`
- Purpose: Emits Linux audit records for device-mapper control and event operations.
- Important symbols/configuration: `dm_audit_log_start()` guards all work on `audit_enabled` and initializes the common `module=... op=...` prefix. `dm_audit_log_ti()` logs target-oriented control/event records and includes target error text for `AUDIT_DM_CTRL`. `dm_audit_log_bio()` logs BIO-oriented events with device major/minor and sector.
- Dependencies/integration: Built on the kernel audit subsystem and DM core objects (`dm_target`, `mapped_device`, `dm_disk`). Exported symbols make these helpers reusable by other DM modules.
- Risks: Audit emission is best-effort; null `audit_buffer` simply drops the record. Control-path logs expose `ti->error` text directly, so message quality depends on target implementations.
- Study notes: Small file, but it defines the actual audit payload shape for DM-related records.
