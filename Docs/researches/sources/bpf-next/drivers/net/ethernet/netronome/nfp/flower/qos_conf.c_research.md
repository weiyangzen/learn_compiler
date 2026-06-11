# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/qos_conf.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/qos_conf.c`
- Purpose: implements QoS/police offload for ingress VF rate limiting and standalone TC action meter offload, plus periodic stats collection.
- Important symbols/config:
  - Wire structs: `nfp_police_config`, `nfp_police_stats_reply`.
  - Capability bits: `NFP_FL_QOS_PPS`, `NFP_FL_QOS_METER`; periodic polling interval `NFP_FL_QOS_UPDATE`.
  - Ingress matchall path: `nfp_flower_install_rate_limiter()`, `remove_rate_limiter()`, `stats_rate_limiter()`.
  - Action meter path: `nfp_setup_tc_act_offload()`, `nfp_act_install_actions()`, `nfp_act_remove_actions()`, `nfp_act_stats_actions()`.
  - Meter tracking: `meter_table`, `nfp_flower_setup_meter_entry()`, `nfp_flower_stats_meter_request_all()`.
- Dependencies: TC matchall/police APIs, `main.h` QoS/meter structs, control-message transport, repr helpers, delayed work, and rhashtable.
- Integration role: supports two offload surfaces:
  - per-representor ingress policing via `TC_SETUP_CLSMATCHALL`
  - generic police action objects via `TC_SETUP_ACT`
- Risks:
  - `qos_rate_limiters` is shared by per-port rate limiters and meter entries; scheduling/canceling the stats work depends on correct cross-feature reference counting.
  - Some unsupported conditions report extack then `continue` rather than fail immediately, so mixed action lists can partially skip entries.
  - Stats are delta-based from cached snapshots; missed polling cycles affect observed values.
- Study notes: separate “port QoS” from “action meter” mentally; they share wire format and stats workqueue but maintain different tables/state.
