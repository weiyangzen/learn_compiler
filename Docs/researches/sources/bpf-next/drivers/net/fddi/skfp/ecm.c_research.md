# Research: sources/bpf-next/drivers/net/fddi/skfp/ecm.c

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/ecm.c`
- Purpose/integration: hardware-independent ECM state machine controlling station insertion/removal, bypass sequencing, trace propagation, and path-test timing; entrypoint `ecm()` loops until stable then calls `ecm_state_change()`.
- Important symbols/deps: states `EC0_OUT`..`EC7_DEINSERT`; timers via `start_ecm_timer()`/`stop_ecm_timer()` wrap `smt_timer_*`; hardware hooks are `sm_pm_bypass_req()`, `sm_pm_bypass_present()`, `sm_pm_get_ls()`, and `sm_ma_control()`; `prop_actions()` bridges ECM trace events to PCM using `cfm_get_mac_input/output()` or `pcm_get_s_port()`.
- Risks/study notes: many transitions depend on dual-attach/bypass presence and `path_test` values `PT_*`; `EC6_CHECK` polls hardware line state rather than relying on interrupts; trace logic clears `trace_prop` after acting, so event ordering matters.
