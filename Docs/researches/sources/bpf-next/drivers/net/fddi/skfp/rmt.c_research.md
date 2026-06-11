# Research: sources/bpf-next/drivers/net/fddi/skfp/rmt.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/rmt.c`
Purpose: Ring Management state machine controlling ring operational state, duplicate address detection, beacon/claim monitoring, directed beacon handling, and MAC availability.

- Important symbols/functions: `rmt_init`, `rmt`, internal `rmt_fsm`, timer helpers `start_rmt_timer{0,1,2}`/`stop_*`, duplicate-address helpers `rmt_dup_actions`, `rmt_reinsert_actions`, `rmt_leave_actions`, `rmt_new_dup_actions`.
- Dependencies: SMT timer layer, ECM event queueing, MAC control hooks (`sm_ma_control`, `sm_mac_check_beacon_claim`, `sm_mac_get_tx_state`), MIB fields under `smc->mib.m[MAC0]`, and platform option `SUPERNET_3`.
- Integration role: governs when the station is isolated, non-operational, ring-operational, duplicate-address states, directed beacon, or trace. It determines when MAC unitdata becomes available and when to disconnect/reconnect.
- Key behavior: uses three timers for non-op, stuck beacon, announce/direct/poll timing; transitions react to ring-op/non-op, beacons, claims, TRT expiry, and duplicate-address results. Duplicate-address policy can either leave the ring or force reinsertion based on configuration.
- Risks: behavior depends on multiple flags (`rm_join`, `rm_loop`, `da_flag`, `bn_flag`, `jm_flag`, `dup_addr_test`) plus asynchronous timer and MAC-state events. Comments note chipset-specific directed-beacon handling on non-Supernet-3 hardware.
- Study notes: focus on the main progression `RM0 -> RM1 -> RM2` and the duplicate-detection branch `RM3/RM4/RM5`. The ACTIONS-state pattern mirrors PCM and is important for reading transitions.
