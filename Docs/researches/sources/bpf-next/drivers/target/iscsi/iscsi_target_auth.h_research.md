# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_auth.h`
- Purpose: CHAP constants, buffer sizes, stage IDs, and the `struct iscsi_chap` declaration used during login authentication.
- Important symbols: digest IDs `CHAP_DIGEST_*`; size limits such as `MAX_CHAP_CHALLENGE_LEN`, `CHAP_CHALLENGE_STR_LEN`, `MAX_RESPONSE_LENGTH`; state constants `CHAP_STAGE_*`; `chap_main_loop()` prototype.
- Dependencies: tied to login negotiation and `struct iscsit_conn`; digest sizes match algorithms used in `iscsi_target_auth.c`.
- Integration role: shared contract between CHAP implementation and negotiation/login code via `conn->auth_protocol`.
- Risks: `digest_name` is declared `unsigned char *` even though string literals are assigned; `MAX_RESPONSE_LENGTH` assumes current supported digests only.
- Study notes: `struct iscsi_chap` is cacheline-aligned and sized around transient login state, not long-lived session auth.
