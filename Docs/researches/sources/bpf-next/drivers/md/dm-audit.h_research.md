# Research: sources/bpf-next/drivers/md/dm-audit.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-audit.h`
- Purpose: Public interface for DM audit logging, with CONFIG-gated no-op fallbacks.
- Important symbols/configuration: `dm_audit_log_bio()` and `dm_audit_log_ti()` are the core entry points; wrappers `dm_audit_log_ctr()`, `dm_audit_log_dtr()`, and `dm_audit_log_target()` standardize operation strings for common target lifecycle/events.
- Dependencies/integration: Includes both DM and audit headers; consumers can call wrappers without carrying audit-specific logic.
- Risks: None substantial in the header itself; the key ABI point is that when `CONFIG_DM_AUDIT` is off, all calls compile away, so callers must not depend on side effects.
- Study notes: This is a clean example of optional instrumentation API design in kernel code.
