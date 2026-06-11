# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.c`
- Purpose: QoS submodule implementing mqprio shaping, TAPRIO/EST scheduling, IET/MAC Merge handling, TX host-port rate limiting, and flower policer offload via ALE multicast/broadcast rate limits.
- Important symbols/config:
  `am65_cpsw_setup_mqprio()` maps Linux TCs/queues into CPSW priorities and optionally programs CIR/EIR shapers.
  `am65_cpsw_taprio_replace()` builds EST admin schedules, writes fetch RAM commands, coordinates CPTS ESTF timers, and manages admin/oper buffer flipping.
  IET support centers on `am65_cpsw_iet_commit_preemptible_tcs()`, verify-time programming, and common/global enable.
  `am65_cpsw_qos_ndo_tx_p0_set_maxrate()` rate-limits host port TX channels sequentially high-to-low.
- Dependencies/integration:
  Called from NUSS netdev ops (`ndo_setup_tc`, `ndo_set_tx_maxrate`) and phylink link-up/down callbacks.
  Depends on CPTS for EST timing (`am65_cpts_estf_enable/disable`, `am65_cpts_ns_gettime`) and ALE for policers.
- Risks:
  Hardware constraints are strict: sequential hi->lo shaping masks, no support for arbitrary TAPRIO command types, no cycle extension, and timer reprogramming restrictions.
  EST state spans software admin/oper pointers and hardware double buffers; state drift is possible if transition tracking is wrong.
  IET behavior is link-mode dependent and partly polled because hardware lacks a completion IRQ.
- Study notes:
  Separate concerns mentally: mqprio/shaper, IET, EST/TAPRIO, flower policers, and host-port maxrate. The EST/CPTS interaction is the most timing-sensitive part.
