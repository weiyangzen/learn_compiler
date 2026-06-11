# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_matcher.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_matcher.c`
**Purpose.** Builds matcher layout for mlx5 software steering: it inspects a match mask, chooses which STE builders are needed, allocates start/end hash tables for NIC/FDB matchers, and links matchers into per-table priority chains.

**Important symbols/configuration.** The many `dr_mask_is_*()` helpers classify mask contents by protocol/features. Capability gates such as `dr_matcher_supp_vxlan_gpe()`, `dr_matcher_supp_tnl_geneve()`, `dr_matcher_supp_tnl_gtpu_*()` and ICMP support checks tie matcher construction to `mlx5dr_cmd_caps`. `dr_matcher_set_ste_builders()` is the core path: it copies the matcher mask into a temporary `struct mlx5dr_match_param`, invokes specific `mlx5dr_ste_build_*()` initializers, and then verifies every mask byte was consumed. `mlx5dr_matcher_select_builders()` later picks the precomputed builder array by outer/inner IPv4/IPv6 combination.

**Dependencies.** Relies on `dr_types.h` types, `mlx5dr_ste_build_pre_check()`, the STE builder API from `dr_ste.c`, hash-table allocation/postsend helpers, Linux list/refcount/mutex primitives, and device capability bits/macros.

**Integration role.** This is the matcher “compile” stage between user-visible match criteria and the low-level STE chain used by rule insertion in `dr_rule.c`. It also owns NIC/FDB matcher lifecycle and list connectivity.

**Risks.** Capability-dependent branches are easy to get wrong: a mask may parse as present but be rejected late if the feature bit is absent. Builder order is semantically important because later code assumes `ste_chain_location` matches builder order. The byte-wise “all mask consumed” check is strict and can reject partially handled fields. `dr_matcher_set_all_ste_builders()` ignores per-combination return codes and only checks whether at least one builder set exists.

**Study notes.** Read this together with `mlx5dr_ste_build_ste_arr()` in `dr_ste.c` and rule insertion in `dr_rule.c`; the temporary mask is intentionally mutated to prove field consumption. The outer/inner split and FDB RX source-port optimization are central behavioral details.
