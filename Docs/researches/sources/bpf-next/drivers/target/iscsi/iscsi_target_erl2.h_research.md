# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.h`
- Purpose: exports ERL2 connection recovery entry management and reallegiance helpers.
- Important symbols: lookup/free/remove APIs for `struct iscsi_conn_recovery`, discard helpers, `iscsit_prepare_cmds_for_reallegiance()`, `iscsit_connection_recovery_transport_reset()`.
- Dependencies: opaque session/command/connection types.
- Integration role: consumed by login/recovery/connection shutdown code.
- Risks: semantics depend on internal list state; header does not reveal which calls require existing locks.
- Study notes: pair with login non-zero TSIH flow and ERL0 cleanup paths to see when ERL2 is actually invoked.
