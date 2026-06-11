# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_ct.h

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_ct.h`
Purpose: public header for TC conntrack offload, defining the per-flow CT attribute payload and register-layout macros used by parser/offload code. Key symbols/config: `struct mlx5_ct_attr`, `zone_to_reg_ct`, `ctstate_to_reg_ct`, `mark_to_reg_ct`, `labels_to_reg_ct`, restore-register macros, `MLX5_CT_ZONE_MASK`, `MLX5_CT_TCP_FLAGS_MASK`; `CONFIG_MLX5_TC_CT` gates real APIs vs inline stubs. Dependencies/integration: consumed by TC parsing/offload code to encode CT metadata into mlx5 metadata registers and to expose init/cleanup/match/action/offload/restore helpers. Risks/study notes: register field placement is ABI-sensitive to firmware steering conventions, and the stub branch deliberately turns CT support into `-EOPNOTSUPP` or inert behavior, so callers must tolerate compiled-out CT.
