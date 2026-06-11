# Research: sources/bpf-next/drivers/net/fddi/skfp/srf.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/srf.c`
- Purpose: Implements SMT Status Report Frame logic and its holdoff/threshold state machine.
- Important symbols/config: `smt_init_evc`, `smt_srf_event`, `smt_send_srf`, `clear_all_rep`, `clear_reported`, `evc_inits`, thresholds `THRESHOLD_2/32`. Excluded when `SLIM_SMT` or `BOOT` is set.
- Dependencies: Depends on event-condition variables in the MIB, `smt_build_frame`, `smt_add_para`, `smt_send_frame`, `smt_get_time`, and `smt_set_timestamp`.
- Integration role: Aggregates condition/event changes from SMT/MAC/PORT logic into standards-style SRF multicast notifications with rate limiting.
- Risks:
  - Uses a fixed `smc->evcs` layout tied to `evc_inits`; mismatches between array sizing and initialization are guarded only by panic checks.
  - Condition/event reporting semantics are subtle: deasserted conditions clear later, repeated events toggle “multiple” bits, and timing behavior changes by state.
- Study notes: `smt_srf_event()` is the key function; it both mutates condition/event bookkeeping and drives the three-state SRF throttling FSM.
