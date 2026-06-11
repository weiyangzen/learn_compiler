# Research: sources/bpf-next/net/sctp/sm_statefuns.c

Source group: `group-004138-efe673f9f22e`
Grouped report: `Docs/researches/groups/group-004138-efe673f9f22e_research.md`

## `sources/bpf-next/net/sctp/sm_statefuns.c`
- Purpose: implements the SCTP state machine actions. Each `sctp_sf_*` function handles one event/state combination and emits side effects through `struct sctp_cmd_seq` rather than mutating everything inline.
- Core pattern: validate packet/chunk state first (`sctp_vtag_verify*`, `sctp_chunk_length_valid`, parameter/error walkers), then enqueue commands with `sctp_add_cmd_sf(...)`, then return an `enum sctp_disposition` telling the higher-level engine whether to continue, discard, abort, or delete the TCB.
- Important symbols:
  - Handshake/association setup: `sctp_sf_do_5_1B_init`, `sctp_sf_do_5_1C_ack`, `sctp_sf_do_5_1D_ce`, `sctp_sf_do_5_1E_ca`.
  - Collision/restart handling: `sctp_sf_do_unexpected_init`, `sctp_tietags_populate`, `sctp_tietags_compare`, `sctp_sf_do_5_2_4_dupcook`, `sctp_sf_do_dupcook_[abcd]`.
  - Shutdown/abort: `sctp_sf_do_9_1_abort`, `__sctp_sf_do_9_1_abort`, `sctp_sf_do_9_2_shutdown`, `sctp_sf_do_9_2_shutdown_ack`, `sctp_sf_do_9_2_final`, `sctp_stop_t1_and_abort`.
  - Data/SACK paths: `sctp_sf_eat_data_6_2`, `sctp_sf_eat_data_fast_4_4`, `sctp_eat_data`, `sctp_sf_eat_sack_6_2`, `sctp_sm_pull_sack`.
  - Extensions: `sctp_sf_do_asconf`, `sctp_sf_do_asconf_ack`, `sctp_sf_do_reconf`, `sctp_sf_eat_fwd_tsn`, `sctp_sf_eat_auth`.
  - OOTB/protocol violations: `sctp_sf_ootb`, `sctp_sf_tabort_8_4_8`, `sctp_sf_abort_violation`, `sctp_sf_violation_*`.
  - Timeout/primitive handlers: `sctp_sf_t1_*`, `sctp_sf_t2_timer_expire`, `sctp_sf_t4_timer_expire`, `sctp_sf_t5_timer_expire`, `sctp_sf_do_prm_*`.
- Dependencies visible here:
  - SCTP core types and command/state interfaces from `<net/sctp/sctp.h>`, `<net/sctp/sm.h>`, `<net/sctp/structs.h>`.
  - `sk_buff` buffer mutation (`skb_pull`, `pskb_pull`, `skb_push`) is central to parsing.
  - Security hooks (`security_sctp_assoc_request`, `security_sctp_assoc_established`) gate association setup.
  - AUTH uses crypto helpers (`crypto_memneq`, HMAC lookup/calc helpers).
  - Trace integration exists via `CREATE_TRACE_POINTS` and `trace_sctp_probe(...)`.
- Integration role: this is the executable behavior behind the declarative tables in `sm_statetable.c`. It bridges wire-format chunks, association state, timers, stats, ULP notifications, and output-packet generation.
- Risks:
  - Parsing is pointer- and length-sensitive; many handlers depend on correct `skb_pull` progression and exact chunk/parameter lengths.
  - State/stat consistency is manual. Many paths increment/decrement `SCTP_MIB_CURRESTAB`, abort counters, and timers independently; regressions here are easy.
  - Restart/collision logic is subtle. Tie-tag comparison and restart address checks are security-relevant and easy to break during refactors.
  - AUTH rules intentionally suppress some aborts; malformed-packet handling differs depending on configured authenticated-abort policy.
  - Memory-failure paths are numerous (`GFP_ATOMIC`) and cleanup branches are complex.
- Study notes:
  - Best entry flow is `sctp_sm_lookup_event` -> selected `sctp_sf_*` handler -> queued `SCTP_CMD_*` effects.
  - Focus first on three clusters: association establishment, shutdown/abort, and data/SACK processing.
  - Helper constructors `sctp_abort_pkt_new`, `sctp_ootb_pkt_new`, and `sctp_send_stale_cookie_err` show how reply packets are built for exceptional paths.
