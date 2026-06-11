# Research: sources/bpf-next/arch/sparc/kernel/pci_sun4v.h

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v.h`
- Purpose: declarations for sun4v PCI hypervisor call wrappers.
- Important symbols: prototypes cover legacy IOMMU map/demap/getmap, config get/put, MSI queue/MSI/message control, and v2 ATU/IOTSB operations (`pci_sun4v_iotsb_*`).
- Dependencies/config: uses `u64`; the semantics implied by names match hypervisor-facing IDs and state enums used in `pci_sun4v.c`.
- Integration role: C-side interface consumed by `pci_common.c` and `pci_sun4v.c`, with implementations in `pci_sun4v_asm.S`.
- Risks: header exposes raw hypervisor calling surface with minimal type safety; callers must supply already-encoded device IDs, queue IDs, and physical addresses.
- Study notes: the split between `iommu_*` and `iotsb_*` APIs mirrors legacy 32-bit DVMA vs ATU-backed 64-bit mapping support.
