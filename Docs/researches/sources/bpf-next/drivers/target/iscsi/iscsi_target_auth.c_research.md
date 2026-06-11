# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.c

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.c`
- Purpose: implements target-side iSCSI CHAP login authentication, including digest selection, challenge generation, initiator response verification, and optional mutual CHAP.
- Important symbols: `chap_get_digest_name()` maps CHAP numeric IDs to kernel crypto names; `chap_check_algorithm()` parses `CHAP_A`; `chap_gen_challenge()` emits `CHAP_C`; `chap_server_open()` initializes `struct iscsi_chap`; `chap_server_compute_hash()` validates `CHAP_N/CHAP_R` and may generate mutual `CHAP_N/CHAP_R`; `chap_main_loop()` drives the two-stage server state machine.
- Dependencies: uses kernel crypto shash API, random generation, hex/base64 helpers, login text parsing from `extract_param()`/`convert_null_to_semi()`, and auth material from `struct iscsi_node_auth`.
- Integration role: called from negotiation code when `AuthMethod=CHAP`; stores per-connection state in `conn->auth_protocol` and returns codes that negotiation maps to login progress/failure.
- Risks: plain `memcmp()` on digests is not constant-time; `strncmp(chap_n, auth->userid, strlen(userid)+1)` deliberately includes NUL but still assumes clean strings; `CHAP_C` size cap is enforced only after decode; auth state is freed eagerly, so callers must not retain stale pointers.
- Study notes: track the login text format exactly: keys are semicolon-delimited after `convert_null_to_semi()`, `CHAP_R` accepts hex or base64, and mutual auth rejects initiator challenge reuse.
