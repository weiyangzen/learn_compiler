# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/conntrack.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/conntrack.c`
- Purpose: merges multi-stage conntrack-related TC and nft flow rules into a single offloaded NFP flower rule, maintains zone state, and aggregates stats.
- Important symbols/configuration:
  - Hashtable params: `nfp_tc_ct_merge_params`, `nfp_nft_ct_merge_params`.
  - Flow classifiers: `is_pre_ct_flow()`, `is_post_ct_flow()`.
  - Merge validators: `nfp_ct_merge_check()`, `nfp_ct_merge_act_check()`, `nfp_ct_check_meta()`, VLAN/NAT-specific checks.
  - Offload synthesis: `nfp_fl_ct_add_offload()`, `nfp_fl_merge_actions_offload()`.
  - Lifecycle handlers: `nfp_fl_ct_handle_pre_ct()`, `...post_ct()`, `...handle_nft_flow()`, `...del_flow()`, `...stats()`.
- Dependencies:
  - Linux TC flower, conntrack/nft flowtable callbacks, rhashtable/xarray/list infrastructure.
  - Reuses flower compile helpers for key/action generation and tunnel bookkeeping.
  - Depends on data structures from `conntrack.h` and broader flower metadata/action code.
- Integration role:
  - This is the orchestration layer that converts a logical conntrack pipeline across chains/zones/nft into one firmware rule when safe.
  - Also supports recursive recirculation across multiple CT zones via `prev_m_entries` and `nfp_fl_create_new_pre_ct()`.
- Risks:
  - Merge logic is complex and correctness-sensitive: masked field compatibility, NAT-induced skip rules, CT metadata matching, recursive zone chaining, and netdev consistency all interact.
  - Many allocations and partial insertions span multiple tables/lists; cleanup paths are nontrivial.
  - nft flow copies are required because callback-owned objects are transient; any missed deep copy would be a use-after-free hazard.
  - Stats accounting fans one hardware flow back into multiple logical flows; stale/reset behavior is subtle.
- Study notes:
  - Start with the model:
    - pre-CT TC flow
    - optional nft flow
    - post-CT TC flow
    - merged offload payload
  - `nfp_fl_ct_add_flow()` shows how software-owned flow copies are built.
  - `nfp_fl_ct_add_offload()` is the best file-local summary of how merged keys/actions are materialized.
