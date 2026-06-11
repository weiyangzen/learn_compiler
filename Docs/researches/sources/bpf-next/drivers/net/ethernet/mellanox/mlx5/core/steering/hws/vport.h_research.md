# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.h

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.h`
- Purpose: minimal public interface for HWS vport/GVMI management.
- Important symbols: init/uninit plus `mlx5hws_vport_get_gvmi()`.
- Integration role: thin layer above command queries so other HWS code can stay cache-oriented.
- Risks: no locking policy is documented here; correctness depends on xarray behavior and external context lifetime.
