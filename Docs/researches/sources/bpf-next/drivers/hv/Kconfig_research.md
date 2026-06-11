# Research: sources/bpf-next/drivers/hv/Kconfig

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hv/Kconfig`
- Purpose: build-time menu for Hyper-V guest, VMBus, utilities, ballooning, root-partition, and VTL support.
- Important configuration: `CONFIG_HYPERV` is the root switch; `CONFIG_HYPERV_VMBUS` defaults to `HYPERV`; `CONFIG_MSHV_ROOT` and `CONFIG_MSHV_VTL` gate root/VTL-specific drivers with strict architecture and page-size constraints.
- Integration role: controls which Hyper-V subsystems in `drivers/hv` are built, including `channel.c` as part of `hv_vmbus`.
- Study notes: comments encode several ABI assumptions, especially 4K page requirement for `MSHV_ROOT` and VTL mode incompatibilities.
