# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sriov.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sriov.c`
Purpose: SR-IOV control plane for mlx5 PFs, including VF enable/disable, VF MSI-X sizing, stored GUID restoration, and VF event notifiers.

Important symbols/configuration: `mlx5_device_enable_sriov()` enables eswitch SR-IOV, enables each VF HCA, sets default dynamic MSI-X count, restores IB GUID/policy state, and marks `vfs_ctx[vf].enabled`; `mlx5_device_disable_sriov()` disables HCAs, tears down eswitch SR-IOV, and waits for outstanding FW page return using `page_counters[MLX5_VF/MLX5_EC_VF]`; `mlx5_core_sriov_configure()` is the PCI callback.

Dependencies/integration: PCI SR-IOV core, eswitch, dynamic VF MSI-X helpers from `pci_irq.c`, page allocator wait logic, devlink locking, and per-VF blocking notifier chains.

Risks: VF enable failures are logged and skipped, so the loop may partially succeed; page-wait behavior differs across num-VF changes, driver unload, ECPF, and EC SR-IOV; stored GUID restore only runs for IB port type and only if prior state exists.

Study notes: `mlx5_get_max_vfs()` has a special ECPF-eswitch-manager path that queries total host VFs from firmware rather than PCI SR-IOV alone.
