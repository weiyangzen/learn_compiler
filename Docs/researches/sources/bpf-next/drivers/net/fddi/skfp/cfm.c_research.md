# Research: sources/bpf-next/drivers/net/fddi/skfp/cfm.c

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/cfm.c`
- Purpose/integration: hardware-independent CFM state machine for SAS/DAS topology selection; computes per-port withhold criteria, drives `fddiSMTCF_State`, updates MIB path/placement/station-status fields, calls `config_mux()`, queues RMT events, and emits `cfm_state_change()`.
- Important symbols/deps: `AFLAG`/`GO_STATE` implement entry-action states; `selection_criteria()` sets `wc_flag`; `cem_priv_state()` manages private port states `CEM_PST_{DOWN,UP,HOLD}` and restarts PCM via `queue_event(EVENT_PCM+port, PC_START)`; `cf_to_ptype[]` maps CFM state to `fddiMACDownstreamPORTType`; `cem_build_path()` serializes path descriptors from fixed `path_*` byte arrays.
- Risks/study notes: behavior is heavily coupled to `smc->y[*]` flags (`cf_join`, `cf_loop`, `pc_mode`, `scrub`) set elsewhere; state numbers must match SMT MIB enums; `cfm_get_mac_input/output()` encode routing assumptions for ECM trace propagation; peer-wrap signaling is compiled out under `SLIM_SMT`.
