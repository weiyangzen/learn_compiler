# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_login.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_login.c`
- Purpose: owns iSCSI login-session and connection bring-up: allocate connection/login/session objects, accept sockets, locate/attach sessions, finalize parameters, and transition to full-feature phase.
- Important symbols: `iscsi_login_init_conn()` allocates login buffers; `iscsi_check_for_session_reinstatement()` handles zero-TSIH post-auth collision with an existing session; `iscsi_login_zero_tsih_s1/s2()` and `iscsi_login_non_zero_tsih_s1/s2()` separate new-session vs add-connection flows; `iscsi_login_post_auth_non_zero_tsih()` handles existing CID / recovery cases; `iscsit_start_kthreads()` launches RX/TX threads; `iscsi_post_login_handler()` registers/attaches the session and wakes RX; `iscsit_setup_np()` / `iscsi_target_setup_login_socket()` / `iscsit_accept_np()` own socket setup/accept; `iscsi_target_login_thread()` is the accept loop.
- Dependencies: target core sessions, negotiation helpers, ERL0/ERL2 recovery, portal-group lookup, per-transport accept/login I/O callbacks, module refs and cpumasks.
- Integration role: this is the front door from network accept through authenticated session establishment and handoff to normal command processing.
- Risks: many paths branch on `zero_tsih`, session state, and transport type; failure cleanup is complex and must restart timers or drop refs correctly; socket/address handling has IPv4-mapped-IPv6 translation logic that affects audit/debug output.
- Study notes: the most useful reading order is accept/init, zero/non-zero TSIH phase split, then `iscsi_post_login_handler()` to see what “successful login” concretely means.
