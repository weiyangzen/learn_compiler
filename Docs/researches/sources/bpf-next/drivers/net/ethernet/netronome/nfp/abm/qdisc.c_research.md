# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/qdisc.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/qdisc.c`
- Purpose: implements qdisc tracking, validation, hardware offload compilation, and stats reporting for ABM offload of `mq`, `red`, and `gred`.
- Important symbols/flow:
  - Qdisc lifecycle: `nfp_abm_qdisc_alloc/find/replace/free/destroy/graft`.
  - Offload recomputation: `nfp_abm_qdisc_offload_update()` clears marks, recompiles from `root_qdisc`, updates `offloaded`, resets unconfigured thresholds to `NFP_ABM_LVL_INFINITY`, then refreshes stats.
  - RED/GRED parameter gates: `nfp_abm_red_check_params()` and `nfp_abm_gred_check_params()` reject unsupported harddrop/WRED/GRIO/min-max mismatches/capability gaps.
  - Stats path: `nfp_abm_stats_update_*()`, `nfp_abm_stats_calculate()`, and `nfp_abm_stats_red_calculate()` accumulate hardware counters into TC-visible deltas.
- Dependencies: ABM control helpers from `main.h`, Linux TC qdisc offload structs, `nfp_cpp` logging, radix trees, `ktime_get()`, queue count from `alink`.
- Integration role: this is the policy layer translating Linux qdisc notifications into hardware queue thresholds/actions and back into TC stats APIs.
- Risks:
  - Hardware writes in `nfp_abm_offload_compile_red()` ignore return values from `nfp_abm_ctrl_set_q_lvl/_act()`, so failures only surface indirectly.
  - Stats correctness depends on preserving/back-adjusting backlog fields during offload transitions.
  - `MQ` destruction is special-cased for unregistering devices because kernel notifications are incomplete; that path is fragile by nature.
- Study notes: offload is only valid for very specific qdisc shapes: root `MQ`, children `RED/GRED`, and in plain RED mode no priority mapping and no child under RED.
