# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.h`
- Purpose: declarations for MMU objects and exported MMU operations.
- Key symbols/config: `struct ipu6_mmu_info` owns the software page tables and aperture metadata; `struct ipu6_mmu` owns hardware blocks, trash-buffer state, readiness flag, and `tlb_invalidate` callback.
- Dependencies/integration/risks: shared between PCI core and subsystem devices (`isys`/`psys`); `ready` is separately locked from page-table edits, so callers must not assume map/unmap implies active hardware; exported map/unmap APIs operate on raw aligned addresses and sizes.
