# Research: sources/bpf-next/drivers/vfio/pci/mlx5/main.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/mlx5/main.c`
Purpose: wires mlx5 migration logic into VFIO device ops, file ops, and the VFIO migration state machine. Important symbols: save/resume file handlers, pre-copy ioctl path, stop-copy buffer preparation, `mlx5vf_pci_step_device_state_locked`, deferred reset handling in `mlx5vf_state_mutex_unlock`, and vfio migration/log ops registration. Dependencies/integration: consumes `cmd.h` services, uses anon inode migration FDs as the userspace transport, and plugs into `vfio_pci_core_*` plus PCI AER reset callbacks. Risks/study notes: state transitions are dense and encode device-specific arcs beyond generic VFIO; save/resume FD cleanup must align with async save work and reset/death paths; pre-copy accounting (`initial_bytes`, `dirty_bytes`, reinit) is subtle and worth tracing end-to-end.
