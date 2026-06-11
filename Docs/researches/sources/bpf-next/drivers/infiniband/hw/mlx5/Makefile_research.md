# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/Makefile

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/Makefile`
Purpose: object composition for the `mlx5_ib` driver.

- Important symbols: `obj-$(CONFIG_MLX5_INFINIBAND) += mlx5_ib.o`, and the `mlx5_ib-y` object list.
- Configuration/details: optional object inclusion is capability/config-driven: `odp.o` for ODP, `ib_rep.o` for eswitch, `devx.o/qos.o/std_types.o` for user access, `macsec.o` for MACsec.
- Dependencies: directly tied to Kconfig symbols like `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, `CONFIG_MLX5_ESWITCH`, `CONFIG_INFINIBAND_USER_ACCESS`, `CONFIG_MLX5_MACSEC`.
- Integration role: documents the module’s internal partitioning; notably `qp.o`, `srq.o`, `wr.o`, `counters.o`, `cong.o`, `ah.o`, `cmd.o` are all separate compilation units.
- Risks: conditional object composition means behavior varies materially by kernel config.
- Study notes: use this as the map of mlx5 IB subsystems before reading implementation files.
