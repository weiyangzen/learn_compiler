# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_nego.c`
- Purpose: implements login-stage parsing/validation, parameter negotiation, authentication dispatch, async socket-callback-based follow-on login PDU handling, and portal/ACL lookup from the first login request.
- Important symbols: utility parsers `convert_null_to_semi()`, `extract_param()`; `iscsi_handle_authentication()` and `iscsi_conn_auth_required()`; request validation `iscsi_target_check_login_request()`; first-request checks; `iscsi_target_locate_portal()` parses `InitiatorName`, `SessionType`, `TargetName`, finds TPG/NACL, and allocates command tags; `iscsi_target_start_negotiation()` and `iscsi_target_do_login()` drive security/operational stage progression; socket callback machinery `iscsi_target_set_sock_callbacks()`, `iscsi_target_sk_data_ready()`, `iscsi_target_sk_state_change()`, and `iscsi_target_do_login_rx()`.
- Dependencies: parameter codec helpers, login code, CHAP auth, transport login I/O, target core ACL/session-tag allocation, kernel socket callbacks and delayed work.
- Integration role: this is the login protocol engine between raw login PDUs and the higher-level session establishment code in `login.c`.
- Risks: async login continuation is concurrency-heavy; flags such as `LOGIN_FLAGS_INITIAL_PDU`, `READ_ACTIVE`, `WRITE_ACTIVE`, and `CLOSED` coordinate process context with socket callbacks; `strstr("CHAP", authtype)` and `strstr("None", authtype)` are unusual argument orders and depend on short exact tokens.
- Study notes: separate pure negotiation logic from socket-callback orchestration; both matter, but the latter is where cleanup races live.
