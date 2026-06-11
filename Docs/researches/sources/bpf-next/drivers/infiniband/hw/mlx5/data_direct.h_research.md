# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/data_direct.h

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/data_direct.h`
- Purpose: header for the Data Direct binding layer.
- Important symbols: `struct mlx5_data_direct_dev` carries `device`, `pdev`, `vuid`, and list linkage; exported entry points are `mlx5_data_direct_ib_reg/unreg()` and PCI driver register/unregister wrappers.
- Dependencies/config: forward-declares `struct mlx5_ib_dev`; depends on Linux `device`, `pci_dev`, and `list_head` from included transitive headers.
- Integration role: minimal ABI between core mlx5 IB code and the auxiliary data-direct PCI driver.
- Risks: interface is intentionally thin; lifetime rules for `vuid` and bind callbacks are implicit rather than documented here.
- Study notes: no feature flags or inline helpers; all policy lives in `data_direct.c`.
