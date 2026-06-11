# Research: sources/bpf-next/include/uapi/xen/privcmd.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/xen/privcmd.h`
Purpose: ioctl ABI for privileged Xen operations such as hypercalls, foreign mappings, device-model ops, IRQ/eventfd wiring, and resource mapping. Integration is low-level userspace tooling; risk is high because structs directly mirror hypervisor-facing concepts and mix userspace pointers with domain IDs and PFN/MFN-like values.
