# Research: sources/bpf-next/drivers/net/fddi/skfp/pcmplc.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/pcmplc.c`
Purpose: Physical Connection Management state machine plus PLC programming/interrupt handling, including link confidence test, line-state signaling, link error monitor, and port MIB maintenance.

- Important symbols/functions: public `pcm_init`, `pcm`, `init_plc` (compat stub), `sm_pm_get_ls`, `plc_config_mux`, `pcm_status_twisted`, `pcm_status_state`, `pcm_rooted_station`, `plc_irq`; core internals `pcm_fsm`, `plc_init`, `plc_go_state`, `plc_send_bits`, `pc_rcode_actions`, `pc_tcode_actions`, `lem_evaluate`, `lem_check_lct`, `sm_ph_lem_start/stop`.
- Dependencies: uses `supern_2.h` PLC register map and bit definitions, SMT timers (`smt_timer_start/stop`), event queue (`queue_event`), ECM/CFM hooks, MIB structures in `smc->mib`, and build options like `SUPERNET_3`, `MOT_ELM`, `CONCENTRATOR`.
- Integration role: owns PHY-side state transitions from OFF/BREAK/TRACE through SIGNAL/JOIN/ACTIVE/MAINT, configures PLC registers accordingly, and translates PLC interrupts into PCM/ECM events.
- Key behavior: `pcm_fsm` mixes software state with hardware-assisted PLC sequencing; signaling bits 0-9 encode neighbor type, accept/reject, LCT mode, loop/MAC intent; LEM is used both during LCT and during active monitoring.
- Risks: dense state/event logic with many side effects on MIB, timers, queueing, and hardware registers. Several hardware-specific workarounds exist, especially around PLC-S/Supernet III signaling and elasticity-buffer errors. Correctness depends on synchronized interpretation of `phy->t_val[]`, `r_val[]`, `p_state`, and PLC IRQ ordering.
- Study notes: read in three passes: `pcm_init` and `plc_init` setup, `pcm_fsm` transitions, then `plc_irq` event injection. The helper tables/constants (`pltm`, interrupt masks, state/event names) are a useful map.
