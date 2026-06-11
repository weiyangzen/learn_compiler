# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.c`
- Purpose: implements baseline DataOUT validation and connection/session cleanup behavior used at ERL0 and as fallback paths for higher ERLs.
- Important symbols: `iscsit_set_dataout_sequence_values()` initializes expected DataOUT ranges; `iscsit_check_pre_dataout()`/`iscsit_check_post_dataout()` validate and advance inbound write data; many static helpers enforce offset/DataSN/`F` bit rules; timer/session cleanup functions like `iscsit_handle_time2retain_timeout()`, `iscsit_start_time2retain_handler()`, `iscsit_stop_time2retain_timer()`, `iscsit_take_action_for_connection_exit()`.
- Dependencies: iSCSI protocol headers, sequence/PDU helpers, ERL1/ERL2 recovery helpers, timers, and transport error handling.
- Integration role: sits on the receive path for write payloads and on lifecycle paths for failed sessions/connections.
- Risks: correctness depends on many negotiated booleans and mutable counters; some paths dump payload and attempt recovery while others fail hard, so a wrong return code changes protocol behavior materially; lock ordering around session/connection shutdown is subtle.
- Study notes: read pre-dataout and post-dataout flow together; they define the target’s protocol enforcement for write bursts.
