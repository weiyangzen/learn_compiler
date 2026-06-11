# Research: sources/bpf-next/drivers/vfio/pci/mlx5/cmd.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/mlx5/cmd.h`
Purpose: declares the mlx5 VFIO migration/page-tracking ABI used across `cmd.c` and `main.c`. Important symbols: migration file state enums, migration header/tag format (`mlx5_vf_migration_header`), buffer/async/tracker/device structs (`mlx5_vhca_data_buffer`, `mlx5_vf_migration_file`, `mlx5_vhca_page_tracker`, `mlx5vf_pci_core_device`), and query flag bits. Dependencies/integration: includes VFIO PCI core plus mlx5 driver/vport/CQ/QP headers and exposes the function surface for migration state transitions, FD cleanup, async save scheduling, and logging ops. Risks/study notes: struct fields encode protocol/state machine assumptions not self-validating at the type level; buffer ownership spans lists, work items, and file lifetimes, so cross-referencing this header with `main.c`/`cmd.c` is essential.
