# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.c`
- Purpose: implements ERL1 features: payload dumping, Data/R2T/Status SNACK handling, within-command recovery, out-of-order CmdSN queuing/execution, and DataOUT timeout recovery.
- Important symbols: `iscsit_dump_data_payload()` drains unread bytes; recovery value builders `iscsit_create_recovery_datain_values_*()`; SNACK handlers `iscsit_handle_recovery_datain_or_r2t()`, `iscsit_handle_status_snack()`, `iscsit_handle_data_ack()`; `iscsit_recover_dataout_sequence()`; OOO CmdSN helpers `iscsit_handle_ooo_cmdsn()`, `iscsit_execute_ooo_cmdsns()`, `iscsit_execute_cmd()`; timer handlers `iscsit_handle_dataout_timeout()`, `iscsit_start/stop/mod_dataout_timer()`.
- Dependencies: DataIN layout code, ERL0/ERL2 helpers, sequence/PDU/R2T metadata, target core execution APIs, transport receive routine `rx_data()`.
- Integration role: provides the main “recover instead of fail immediately” logic above ERL0, and also deferred execution for command-window holes.
- Risks: many recovery paths mutate shared command state after partial progress; `iscsit_execute_cmd()` mixes protocol dispatch and deferred execution policy, so state bugs can become double-execution or missed completion bugs; timeout handler runs from timer context and escalates to connection reinstatement.
- Study notes: split study into three concerns: SNACK handling, OOO CmdSN machinery, and DataOUT timeout recovery.
