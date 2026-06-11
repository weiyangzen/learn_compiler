# Research: sources/bpf-next/include/net/sctp/sm.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/sm.h`
- Purpose: SCTP state-machine interface and chunk-construction API.
- Important symbols: `enum sctp_disposition`, `sctp_state_fn_t`, `struct sctp_sm_table_entry`, dozens of `sctp_sf_*` state-function prototypes, `sctp_sm_lookup_event()`, `sctp_do_sm()`, chunk builders like `sctp_make_init()`, `sctp_make_abort()`, `sctp_make_auth()`, and inline protocol checks like `sctp_vtag_verify()`.
- Dependencies/integration: sits directly on top of `command.h` and `sctp.h`; event dispatch consults tables here, state functions emit commands defined in `command.h`, and chunk builders feed outbound queues.
- Risks: correctness depends on protocol-specific acceptance logic, especially verification tag checks, timer dispatch, and event/state table coverage. This is a dense behavioral boundary.
- Study notes: separate the file mentally into three layers: dispatch/types, state-function prototypes, and chunk/convenience helpers. The inline TSN/MID comparison macros encode wraparound-safe ordering rules.
