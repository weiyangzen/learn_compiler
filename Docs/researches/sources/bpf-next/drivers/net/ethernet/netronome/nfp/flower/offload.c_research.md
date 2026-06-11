# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/offload.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/offload.c`
- Purpose: main TC flower offload orchestration layer. It validates matches, computes NFP key layout, allocates/compiles flows, sends add/del/mod messages, and handles merged-flow and pre-tunnel flow special cases.
- Important symbols/config:
  - Validation masks: `NFP_FLOWER_WHITELIST_DISSECTOR`, tunnel-specific required dissectors, supported TCP/control flags.
  - Key calculation: `nfp_flower_calculate_key_layers()`.
  - Flow lifecycle: `nfp_flower_add_offload()`, `nfp_flower_del_offload()`, `nfp_flower_get_stats()`, `nfp_flower_repr_offload()`.
  - Merge support: `nfp_flower_can_merge()`, `nfp_flower_merge_action()`, `nfp_flower_merge_offloaded_flows()`, `nfp_flower_del_linked_merge_flows()`.
  - TC binding: `nfp_flower_setup_tc*()` for direct and indirect blocks.
- Dependencies: `match.c`, metadata management, action compilation (declared in `main.h`), conntrack helpers, QoS offload, tunnel helpers, repr/netdev helpers, and firmware control-message transport.
- Integration role: bridge between kernel TC callbacks and device-specific flow programming. This is the top-level entry for ingress flower rules and matchall QoS on representors.
- Risks:
  - Merge eligibility depends on interpreting action side effects into a synthetic mask bitmap; unsupported or newly added action opcodes can silently block merging.
  - Pre-tunnel validation is strict and ABI-sensitive; firmware feature differences (`DECAP_V2`, QinQ) materially change allowed matches/actions.
  - Flow teardown frees merged-flow relationships and tunnel state on best-effort basis even after transmit errors.
- Study notes: read in order: `nfp_flower_calculate_key_layers()` -> `nfp_flower_add_offload()` -> merge/pre-tunnel helpers -> `nfp_flower_del_offload()`.
