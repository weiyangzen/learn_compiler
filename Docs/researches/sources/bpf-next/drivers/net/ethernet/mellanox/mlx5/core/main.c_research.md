# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/main.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/main.c`
- Purpose: main mlx5 core PCI driver lifecycle: probe/remove, firmware/HCA bring-up, capability querying and setting, load/unload, error recovery, and orchestration of many subsystems.
- Key symbols: `mlx5_init_one`, `mlx5_uninit_one`, `mlx5_load_one`, `mlx5_unload_one`, `mlx5_mdev_init/uninit`, `probe_one`, `remove_one`, `mlx5_core_driver`; important helpers include `wait_fw_init`, `set_hca_cap`, `mlx5_function_enable/open/setup`, `mlx5_init_once`, `mlx5_load`.
- Dependencies/integration: central nexus for PCI, devlink, command interface, health, page allocator, EQ/IRQ, flow steering, eswitch, SR-IOV, FPGA, clock, VXLAN/Geneve, MACsec-capable pieces indirectly, Socket-Direct-related state, notifier init, and many compile-time features.
- Configuration/details: module params `debug_mask` and `prof_sel`; capability setting logic selectively mutates HCA caps (ODP, atomics, RoCE, port selection, general_2, etc.); `types[]` drives HCA-cap allocation; recovery path distinguishes full vs light probe.
- Risks: extremely deep init/unwind chains; correctness depends on preserving teardown ordering. Some helper paths intentionally continue on non-fatal optional-feature failures. `mlx5_try_fast_unload()` changes behavior under panic/shutdown and can skip full software cleanup. Capability-setting logic mixes current caps, max caps, devlink params, and firmware writeability, which is easy to regress.
- Study notes: read this as layered phases: `mdev_init` allocates software state, `pci_init` maps hardware, `function_setup` makes FW/HCA usable, `init_once` allocates long-lived subsystems, `load` starts runtime services, then device registration happens. Error handlers reverse roughly that order.
