# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.c`
- Purpose: implements ERL2 connection recovery bookkeeping, especially “reallegiance” of outstanding commands from a failed connection to session recovery structures.
- Important symbols: active/inactive connection recovery list attach helpers; `iscsit_get_inactive_connection_recovery_entry()`; cleanup functions for recovery entries and commands; `iscsit_discard_cr_cmds_by_expstatsn()`; `iscsit_discard_unacknowledged_ooo_cmdsns_for_conn()`; `iscsit_prepare_cmds_for_reallegiance()`; `iscsit_connection_recovery_transport_reset()`.
- Dependencies: session recovery lists and locks, command objects, DataIN request cleanup, DataOUT timers, target task waiting, and ERL1/ERL0 helpers.
- Integration role: used when ERL2 attempts to preserve session state across connection loss rather than tearing the session down.
- Risks: heavy lock choreography across session, connection, and recovery-entry lists; command ownership is intentionally moved by nulling `cmd->conn`; mistakes here would leak commands or free them twice.
- Study notes: “inactive” means waiting for reassignment/ack processing, “active” means undergoing or completing recovery; follow `cmd->cr` ownership carefully.
