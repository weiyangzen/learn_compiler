# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.c`
- Purpose: embedded-CPU PF support, especially enabling/disabling the external host PF HCA and cleaning up host-owned page accounting.
- Key symbols: `mlx5_read_embedded_cpu`, `mlx5_cmd_host_pf_enable_hca`, `mlx5_cmd_host_pf_disable_hca`, `mlx5_ec_init`, `mlx5_ec_cleanup`.
- Dependencies/integration: gated by `mlx5_core_is_ecpf()` and eswitch-manager policy; uses direct HCA commands and eswitch helpers to administratively manage host PF access.
- Risks/study notes: host PF enable/disable is skipped when ECPF-as-eswitch-manager is expected to administer host PF elsewhere; cleanup waits for host PF/VF page reclamation and only warns on timeout.
