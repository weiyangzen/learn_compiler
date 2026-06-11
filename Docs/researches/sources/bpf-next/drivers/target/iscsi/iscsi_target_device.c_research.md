# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_device.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_device.c`
- Purpose: maintains session command-window accounting (`CmdSN`/`MaxCmdSN`) for discovery and normal sessions.
- Important symbols: `iscsit_determine_maxcmdsn()` seeds session window from ACL queue depth; `iscsit_increment_maxcmdsn()` increments `sess->max_cmd_sn` once per non-immediate command.
- Dependencies: target core session/ACL objects and `struct iscsit_cmd` flags like `immediate_cmd` and `maxcmdsn_inc`.
- Integration role: login finalization calls `iscsit_determine_maxcmdsn()`, and command completion/flow control paths use `iscsit_increment_maxcmdsn()`.
- Risks: relies on callers to avoid double increments via `cmd->maxcmdsn_inc`; discovery-session special case skips ACL-based sizing entirely.
- Study notes: this is narrow but central to iSCSI command-window semantics.
