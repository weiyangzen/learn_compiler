# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/main.h

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/main.h`
- Purpose: central Flower offload interface/state header for the Netronome NFP driver. It defines feature flags, per-app/per-flow data structures, tunnel/LAG/QoS state, and the exported APIs used across Flower compilation, metadata, tunnel, QoS, and offload code.
- Important symbols/config:
  - Feature bits: `NFP_FL_FEATS_*`, enabled bits `NFP_FL_ENABLE_*`, and aggregate `NFP_FL_FEATS_HOST`.
  - Resource sizing: `NFP_FLOWER_MASK_ENTRY_RS`, `NFP_FLOWER_KEY_MAX_LW`, `NFP_FL_MASK_REUSE_TIME_NS`, stats ID bitfields `NFP_FL_STAT_ID_*`.
  - Core state: `struct nfp_flower_priv` owns flow tables, stats, tunnel offload lists, QoS/meter tables, conntrack tables, merge tables, neighbor/pre-tunnel tracking, and serialization locks.
  - Per-flow state: `struct nfp_fl_payload` carries metadata, compiled key/mask/action blobs, tunnel endpoint references, merge links, and pre-tunnel details.
  - Merge/pre-tunnel helpers: `nfp_flower_is_merge_flow()`, `nfp_flower_internal_port_can_offload()`.
- Dependencies: Linux TC flower (`flow_rule`, `flow_offload`), netdevices, workqueues, `rhashtable`, `idr/ida`, tunnel/bridge helpers, and `cmsg.h` wire-format structs.
- Integration role: contract layer tying together `match.c`, `metadata.c`, `offload.c`, `qos_conf.c`, and `tunnel_conf.c`; also exposes rhashtable parameter objects used by multiple modules.
- Risks:
  - `struct nfp_flower_priv` is highly stateful and lock-heavy; correctness depends on consistent lock ordering across modules.
  - `tc_flower_cookie == (unsigned long)flow_pay` is used to identify merge flows; this relies on pointer identity staying unique and never being confused with TC cookies.
  - Several feature bits gate ABI/wire behavior; mismatched firmware feature interpretation would cause incorrect message layouts.
- Study notes: start from `nfp_flower_priv`, then trace how `nfp_fl_payload` is populated, inserted into `flow_table`, transmitted, and later torn down.
