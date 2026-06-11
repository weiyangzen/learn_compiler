# Research: sources/bpf-next/include/linux/mlx5/transobj.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/transobj.h`
- Purpose: prototypes for MLX5 transport-object lifecycle management plus hairpin abstractions.
- Important symbols: alloc/dealloc transport domain APIs, create/modify/query/destroy functions for RQ/SQ/TIR/TIS/RQT, `struct mlx5_hairpin_params`, `struct mlx5_hairpin`, and hairpin create/destroy helpers.
- Dependencies: includes `<linux/mlx5/driver.h>`, uses `u32/u16/bool`, and depends on `struct mlx5_core_dev`.
- Integration role: this is the software-facing control plane for transport objects used by netdev/RDMA subsystems. The `u32 *in/out` command buffers show that call sites construct raw MLX5 command mailboxes externally.
- Risks: buffer ownership and sizing are caller-managed for most APIs, so misuse is easy. Hairpin state spans two devices (`func_mdev`, `peer_mdev`) and explicitly tracks `peer_gone`, which implies teardown races matter.
- Study notes: follow the hairpin path separately from basic SQ/RQ/TIR/TIS flows. The header suggests a thin wrapper over firmware commands rather than rich type-safe object builders.
