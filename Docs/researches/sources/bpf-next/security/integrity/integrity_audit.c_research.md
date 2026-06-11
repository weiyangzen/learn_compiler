# Research: sources/bpf-next/security/integrity/integrity_audit.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/integrity_audit.c`
- Purpose: emits integrity subsystem audit records and parses the boot param controlling informational audit noise.
- Important symbols: `integrity_audit_setup()` parses `integrity_audit=` boot arg; `integrity_audit_msg()` is a thin wrapper; `integrity_audit_message()` formats PID/UID/loginuid/session/op/cause/comm/name/dev/inode/result.
- Dependencies/config: uses kernel audit APIs and `integrity.h`; global `integrity_audit_info` gates informational messages.
- Integration role: shared audit sink for IMA/EVM/integrity call sites.
- Risks/study notes: `audit_info == 1` is treated specially as skippable info-level output; record formatting is stringly typed, so downstream audit tooling depends on field names staying stable.
