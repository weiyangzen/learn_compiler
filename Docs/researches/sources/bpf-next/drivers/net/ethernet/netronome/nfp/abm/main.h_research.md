# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.h

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.h`
- Purpose: shared ABI/state header for the NFP ABM traffic-control offload path. It defines the driver-side model for RED/GRED/MQ qdiscs, per-link queue state, stats containers, and the control-plane entry points used by the rest of the ABM code.
- Important symbols/config:
  - `NFP_ABM_STATS_REFRESH_IVAL` throttles hardware stats refreshes to 2.5 ms.
  - `enum nfp_abm_q_action` is the firmware action set for threshold crossings.
  - `struct nfp_abm` holds firmware capability/state: band counts, supported actions, threshold/action arrays, priority-map sizing, runtime symbols (`q_lvls`, `qm_stats`, `q_stats`), and `eswitch_mode`.
  - `struct nfp_qdisc` is the core in-memory qdisc tree node, with `use_cnt`, `children`, `params_ok`, `offload_mark`, `offloaded`, plus MQ or RED/GRED-specific stats/config.
  - `struct nfp_abm_link` ties one vNIC to queue topology, DSCP/default-band state, the root qdisc, and a radix tree of tracked qdiscs.
- Dependencies: Linux TC/devlink APIs, radix tree/list helpers, `MAX_DPs`, `nfp_app`, `nfp_net`, and runtime symbol support from other NFP code.
- Integration role: this header is the contract between qdisc orchestration (`qdisc.c`) and low-level firmware control helpers declared here (`nfp_abm_ctrl_*`).
- Risks:
  - `NFP_QDISC_UNTRACKED` is a sentinel pointer, so callers must distinguish null vs sentinel vs real node carefully.
  - Threshold/action arrays are sized indirectly by capability fields; mismatches would corrupt control writes.
  - `parent_handle` is documented as unreliable after grafting, so callers should not treat it as authoritative topology.
- Study notes: the offload model is “compile desired qdisc tree into per-band/per-queue thresholds/actions,” with stats stored both current and previously reported to emit deltas back to TC.
