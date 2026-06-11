## `sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.c`
- Purpose: implements target-side iSCSI CHAP login authentication, including digest selection, challenge generation, initiator response verification, and optional mutual CHAP.
- Important symbols: `chap_get_digest_name()` maps CHAP numeric IDs to kernel crypto names; `chap_check_algorithm()` parses `CHAP_A`; `chap_gen_challenge()` emits `CHAP_C`; `chap_server_open()` initializes `struct iscsi_chap`; `chap_server_compute_hash()` validates `CHAP_N/CHAP_R` and may generate mutual `CHAP_N/CHAP_R`; `chap_main_loop()` drives the two-stage server state machine.
- Dependencies: uses kernel crypto shash API, random generation, hex/base64 helpers, login text parsing from `extract_param()`/`convert_null_to_semi()`, and auth material from `struct iscsi_node_auth`.
- Integration role: called from negotiation code when `AuthMethod=CHAP`; stores per-connection state in `conn->auth_protocol` and returns codes that negotiation maps to login progress/failure.
- Risks: plain `memcmp()` on digests is not constant-time; `strncmp(chap_n, auth->userid, strlen(userid)+1)` deliberately includes NUL but still assumes clean strings; `CHAP_C` size cap is enforced only after decode; auth state is freed eagerly, so callers must not retain stale pointers.
- Study notes: track the login text format exactly: keys are semicolon-delimited after `convert_null_to_semi()`, `CHAP_R` accepts hex or base64, and mutual auth rejects initiator challenge reuse.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.h`
- Purpose: CHAP constants, buffer sizes, stage IDs, and the `struct iscsi_chap` declaration used during login authentication.
- Important symbols: digest IDs `CHAP_DIGEST_*`; size limits such as `MAX_CHAP_CHALLENGE_LEN`, `CHAP_CHALLENGE_STR_LEN`, `MAX_RESPONSE_LENGTH`; state constants `CHAP_STAGE_*`; `chap_main_loop()` prototype.
- Dependencies: tied to login negotiation and `struct iscsit_conn`; digest sizes match algorithms used in `iscsi_target_auth.c`.
- Integration role: shared contract between CHAP implementation and negotiation/login code via `conn->auth_protocol`.
- Risks: `digest_name` is declared `unsigned char *` even though string literals are assigned; `MAX_RESPONSE_LENGTH` assumes current supported digests only.
- Study notes: `struct iscsi_chap` is cacheline-aligned and sized around transient login state, not long-lived session auth.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_configfs.c`
- Purpose: exposes iSCSI target configuration and runtime status through configfs and registers the iSCSI fabric ops with target core.
- Important symbols: portal enable/disable helpers `lio_target_np_driver_show/store()`; network portal creation/removal `lio_target_call_addnptotpg()`/`lio_target_call_delnpfromtpg()`; many `CONFIGFS_ATTR` macro expansions for NACL, TPG, auth, params; `iscsi_ops` fabric vtable.
- Dependencies: configfs, target core fabric APIs, transport-layer helpers, statistics config items, auth/node attribute setters, and portal-group lifecycle functions.
- Integration role: this is the user-kernel control plane for creating TIQNs/TPGs/NPs/ACLs, adjusting auth and parameter negotiation defaults, and wiring target core callbacks to the iSCSI fabric implementation.
- Risks: many string stores use `snprintf(auth->name, ...)` directly from configfs input, preserving trailing newline unless userspace strips it; capability checks protect secrets but values are still stored in plain memory; portal parsing is manual and easy to misread for IPv6 bracket handling.
- Study notes: the file is mostly macro-generated configfs plumbing; the high-value parts are portal parsing, auth flag bookkeeping, discovery-auth enforcement, and the final `iscsi_ops` table.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.c`
- Purpose: computes outbound DataIN PDU offsets, lengths, flags, and DataSN progression for all combinations of `DataSequenceInOrder` and `DataPDUInOrder`, including recovery retransmission.
- Important symbols: datain request lifecycle `iscsit_allocate_datain_req()`, `iscsit_attach_datain_req()`, `iscsit_free_*()`; four policy functions `iscsit_set_datain_values_{yes,no}_and_{yes,no}()`; dispatcher `iscsit_get_datain_values()`.
- Dependencies: session negotiation values (`MaxBurstLength`, `MaxRecvDataSegmentLength`, ERL flags), sequence/PDU holders from `iscsi_target_seq_pdu_list.h`, and recovery setup from ERL1 helpers.
- Integration role: used when transmitting read data so the target honors negotiated ordering semantics and can resume correctly during DataIN recovery.
- Risks: behavior depends heavily on mutable per-command/per-recovery counters; wrong initialization of `seq_list`/`pdu_list` elsewhere will surface here as silent mis-segmentation; completion semantics differ between normal and recovery paths.
- Study notes: compare the four variants side by side; the main axes are whether offsets come from global command progress vs sequence state, and whether layout is precomputed from `pdu` holders.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_datain_values.h`
- Purpose: exports DataIN request allocation and value-generation APIs.
- Important symbols: prototypes for `iscsit_allocate_datain_req()`, attach/free helpers, `iscsit_get_datain_req()`, and `iscsit_get_datain_values()`.
- Dependencies: opaque `struct iscsit_cmd`, `struct iscsi_datain`, and `struct iscsi_datain_req`.
- Integration role: small interface boundary between response-path code and DataIN layout logic.
- Risks: header does not document ownership/lifetime rules; callers need to know list locking discipline from implementation.
- Study notes: use together with `iscsi_target_datain_values.c`; the header alone is intentionally thin.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_device.c`
- Purpose: maintains session command-window accounting (`CmdSN`/`MaxCmdSN`) for discovery and normal sessions.
- Important symbols: `iscsit_determine_maxcmdsn()` seeds session window from ACL queue depth; `iscsit_increment_maxcmdsn()` increments `sess->max_cmd_sn` once per non-immediate command.
- Dependencies: target core session/ACL objects and `struct iscsit_cmd` flags like `immediate_cmd` and `maxcmdsn_inc`.
- Integration role: login finalization calls `iscsit_determine_maxcmdsn()`, and command completion/flow control paths use `iscsit_increment_maxcmdsn()`.
- Risks: relies on callers to avoid double increments via `cmd->maxcmdsn_inc`; discovery-session special case skips ACL-based sizing entirely.
- Study notes: this is narrow but central to iSCSI command-window semantics.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_device.h`
- Purpose: declares the MaxCmdSN helpers.
- Important symbols: `iscsit_determine_maxcmdsn()`, `iscsit_increment_maxcmdsn()`.
- Dependencies: opaque session/command structs.
- Integration role: simple cross-file interface for command-window logic.
- Risks: none beyond caller misuse of the exported semantics.
- Study notes: pair with login/session management code to see when the window is initialized vs advanced.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.c`
- Purpose: implements baseline DataOUT validation and connection/session cleanup behavior used at ERL0 and as fallback paths for higher ERLs.
- Important symbols: `iscsit_set_dataout_sequence_values()` initializes expected DataOUT ranges; `iscsit_check_pre_dataout()`/`iscsit_check_post_dataout()` validate and advance inbound write data; many static helpers enforce offset/DataSN/`F` bit rules; timer/session cleanup functions like `iscsit_handle_time2retain_timeout()`, `iscsit_start_time2retain_handler()`, `iscsit_stop_time2retain_timer()`, `iscsit_take_action_for_connection_exit()`.
- Dependencies: iSCSI protocol headers, sequence/PDU helpers, ERL1/ERL2 recovery helpers, timers, and transport error handling.
- Integration role: sits on the receive path for write payloads and on lifecycle paths for failed sessions/connections.
- Risks: correctness depends on many negotiated booleans and mutable counters; some paths dump payload and attempt recovery while others fail hard, so a wrong return code changes protocol behavior materially; lock ordering around session/connection shutdown is subtle.
- Study notes: read pre-dataout and post-dataout flow together; they define the target’s protocol enforcement for write bursts.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl0.h`
- Purpose: exports ERL0/dataout/timer/connection-exit helpers.
- Important symbols: pre/post DataOUT checks, Time2Retain timer handlers, connection reinstatement trigger, ERL0 fallback, exit handling.
- Dependencies: opaque command/connection/session types and `bool`.
- Integration role: consumed by login, receive, and recovery code.
- Risks: prototypes expose concurrency-sensitive operations without documenting required locks, except one lockdep assertion in implementation.
- Study notes: use as a map of the main ERL0 entry points.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.c`
- Purpose: implements ERL1 features: payload dumping, Data/R2T/Status SNACK handling, within-command recovery, out-of-order CmdSN queuing/execution, and DataOUT timeout recovery.
- Important symbols: `iscsit_dump_data_payload()` drains unread bytes; recovery value builders `iscsit_create_recovery_datain_values_*()`; SNACK handlers `iscsit_handle_recovery_datain_or_r2t()`, `iscsit_handle_status_snack()`, `iscsit_handle_data_ack()`; `iscsit_recover_dataout_sequence()`; OOO CmdSN helpers `iscsit_handle_ooo_cmdsn()`, `iscsit_execute_ooo_cmdsns()`, `iscsit_execute_cmd()`; timer handlers `iscsit_handle_dataout_timeout()`, `iscsit_start/stop/mod_dataout_timer()`.
- Dependencies: DataIN layout code, ERL0/ERL2 helpers, sequence/PDU/R2T metadata, target core execution APIs, transport receive routine `rx_data()`.
- Integration role: provides the main “recover instead of fail immediately” logic above ERL0, and also deferred execution for command-window holes.
- Risks: many recovery paths mutate shared command state after partial progress; `iscsit_execute_cmd()` mixes protocol dispatch and deferred execution policy, so state bugs can become double-execution or missed completion bugs; timeout handler runs from timer context and escalates to connection reinstatement.
- Study notes: split study into three concerns: SNACK handling, OOO CmdSN machinery, and DataOUT timeout recovery.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl1.h`
- Purpose: declares ERL1 recovery, OOO command, and DataOUT timer APIs.
- Important symbols: payload dump, recovery-datain builders, SNACK handlers, `iscsit_execute_cmd()`, OOO queue functions, timeout handlers.
- Dependencies: opaque connection/session/command/PDU/recovery structs and `itt_t`.
- Integration role: interface layer for receive path, timers, and higher recovery logic.
- Risks: API surface is broad and stateful; ordering requirements are implicit in implementation.
- Study notes: good checklist for ERL1 feature coverage.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.c`
- Purpose: implements ERL2 connection recovery bookkeeping, especially “reallegiance” of outstanding commands from a failed connection to session recovery structures.
- Important symbols: active/inactive connection recovery list attach helpers; `iscsit_get_inactive_connection_recovery_entry()`; cleanup functions for recovery entries and commands; `iscsit_discard_cr_cmds_by_expstatsn()`; `iscsit_discard_unacknowledged_ooo_cmdsns_for_conn()`; `iscsit_prepare_cmds_for_reallegiance()`; `iscsit_connection_recovery_transport_reset()`.
- Dependencies: session recovery lists and locks, command objects, DataIN request cleanup, DataOUT timers, target task waiting, and ERL1/ERL0 helpers.
- Integration role: used when ERL2 attempts to preserve session state across connection loss rather than tearing the session down.
- Risks: heavy lock choreography across session, connection, and recovery-entry lists; command ownership is intentionally moved by nulling `cmd->conn`; mistakes here would leak commands or free them twice.
- Study notes: “inactive” means waiting for reassignment/ack processing, “active” means undergoing or completing recovery; follow `cmd->cr` ownership carefully.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_erl2.h`
- Purpose: exports ERL2 connection recovery entry management and reallegiance helpers.
- Important symbols: lookup/free/remove APIs for `struct iscsi_conn_recovery`, discard helpers, `iscsit_prepare_cmds_for_reallegiance()`, `iscsit_connection_recovery_transport_reset()`.
- Dependencies: opaque session/command/connection types.
- Integration role: consumed by login/recovery/connection shutdown code.
- Risks: semantics depend on internal list state; header does not reveal which calls require existing locks.
- Study notes: pair with login non-zero TSIH flow and ERL0 cleanup paths to see when ERL2 is actually invoked.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_login.c`
- Purpose: owns iSCSI login-session and connection bring-up: allocate connection/login/session objects, accept sockets, locate/attach sessions, finalize parameters, and transition to full-feature phase.
- Important symbols: `iscsi_login_init_conn()` allocates login buffers; `iscsi_check_for_session_reinstatement()` handles zero-TSIH post-auth collision with an existing session; `iscsi_login_zero_tsih_s1/s2()` and `iscsi_login_non_zero_tsih_s1/s2()` separate new-session vs add-connection flows; `iscsi_login_post_auth_non_zero_tsih()` handles existing CID / recovery cases; `iscsit_start_kthreads()` launches RX/TX threads; `iscsi_post_login_handler()` registers/attaches the session and wakes RX; `iscsit_setup_np()` / `iscsi_target_setup_login_socket()` / `iscsit_accept_np()` own socket setup/accept; `iscsi_target_login_thread()` is the accept loop.
- Dependencies: target core sessions, negotiation helpers, ERL0/ERL2 recovery, portal-group lookup, per-transport accept/login I/O callbacks, module refs and cpumasks.
- Integration role: this is the front door from network accept through authenticated session establishment and handoff to normal command processing.
- Risks: many paths branch on `zero_tsih`, session state, and transport type; failure cleanup is complex and must restart timers or drop refs correctly; socket/address handling has IPv4-mapped-IPv6 translation logic that affects audit/debug output.
- Study notes: the most useful reading order is accept/init, zero/non-zero TSIH phase split, then `iscsi_post_login_handler()` to see what “successful login” concretely means.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_login.h`
- Purpose: declares login/socket/session-establishment entry points.
- Important symbols: session reinstatement checks, NP setup/accept, login RX/TX helpers, kthread startup, post-login handoff, and accept-loop thread entry.
- Dependencies: opaque login/NP/connection types and `bool`.
- Integration role: interface between transport code, negotiation code, and the login-thread implementation.
- Risks: the header hides that some functions consume or free `conn` on failure, so lifecycle expectations come from implementation.
- Study notes: use it as a map of login phases rather than a self-sufficient contract.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.c`
- Purpose: implements login-stage parsing/validation, parameter negotiation, authentication dispatch, async socket-callback-based follow-on login PDU handling, and portal/ACL lookup from the first login request.
- Important symbols: utility parsers `convert_null_to_semi()`, `extract_param()`; `iscsi_handle_authentication()` and `iscsi_conn_auth_required()`; request validation `iscsi_target_check_login_request()`; first-request checks; `iscsi_target_locate_portal()` parses `InitiatorName`, `SessionType`, `TargetName`, finds TPG/NACL, and allocates command tags; `iscsi_target_start_negotiation()` and `iscsi_target_do_login()` drive security/operational stage progression; socket callback machinery `iscsi_target_set_sock_callbacks()`, `iscsi_target_sk_data_ready()`, `iscsi_target_sk_state_change()`, and `iscsi_target_do_login_rx()`.
- Dependencies: parameter codec helpers, login code, CHAP auth, transport login I/O, target core ACL/session-tag allocation, kernel socket callbacks and delayed work.
- Integration role: this is the login protocol engine between raw login PDUs and the higher-level session establishment code in `login.c`.
- Risks: async login continuation is concurrency-heavy; flags such as `LOGIN_FLAGS_INITIAL_PDU`, `READ_ACTIVE`, `WRITE_ACTIVE`, and `CLOSED` coordinate process context with socket callbacks; `strstr("CHAP", authtype)` and `strstr("None", authtype)` are unusual argument orders and depend on short exact tokens.
- Study notes: separate pure negotiation logic from socket-callback orchestration; both matter, but the latter is where cleanup races live.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.h`
- Purpose: public declarations for negotiation helpers and value-format constants.
- Important symbols: `DECIMAL`, `HEX`, `BASE64`; parser helpers; login validation/portal lookup/negotiation entry points; `iscsi_conn_auth_required()`.
- Dependencies: opaque connection/login/NP types.
- Integration role: shared boundary for login, auth, and text-parameter code.
- Risks: numeric encoding constants are reused in auth parsing and must match caller expectations.
- Study notes: compact header; most semantics are in `iscsi_target_nego.c`.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nodeattrib.c`
- Purpose: manages per-initiator node attribute defaults and setters, including timeouts, randomization toggles, auth inheritance, and default ERL.
- Important symbols: `iscsit_set_default_node_attribues()` seeds attributes from TPG defaults; setters `iscsit_na_dataout_timeout*`, `iscsit_na_nopin_*`, `iscsit_na_random_*`, `iscsit_na_default_erl()` validate and store values.
- Dependencies: node ACL/session structures, NOP-In timer helpers, TPG defaults, and constant bounds/macros defined elsewhere.
- Integration role: backing implementation for configfs NACL attribute writes and session behavior such as DataOUT timeout retries and keepalive/NOP-In policy.
- Risks: typo-like macro name `NA_DATAOUT_TIMEOUT_MIX` is used as lower bound in code and may be intentional but is worth checking; changing `nopin_timeout` from zero re-enables timers on all logged-in connections for that ACL.
- Study notes: the only dynamic side effect in setters is NOP-In timer restart; most others are pure validation/store.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nodeattrib.h`
- Purpose: declares node-attribute defaulting and setter APIs.
- Important symbols: `iscsit_set_default_node_attribues()` and the per-attribute setters.
- Dependencies: opaque ACL and TPG types.
- Integration role: small interface used mainly by configfs and TPG/session setup code.
- Risks: naming typo in `set_default_node_attribues` is part of the interface and therefore stable ABI within this codebase.
- Study notes: minimal header; read with `iscsi_target_configfs.c` to see external entry points.
