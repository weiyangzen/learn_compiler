# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/dmah.h

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dmah.h`
- Purpose: header for mlx5 DMA hint objects.
- Important symbols: `struct mlx5_ib_dmah` extends `ib_dmah` with `st_index`; `to_mdmah()` provides container conversion; exports `mlx5_ib_dev_dmah_ops`.
- Dependencies/config: includes `mlx5_ib.h`.
- Integration role: minimal shared type definition for `dmah.c` and device-op registration.
- Risks: none beyond ordinary lifetime coupling to `ib_dmah`.
- Study notes: no UAPI definitions here; only in-kernel extension state.
