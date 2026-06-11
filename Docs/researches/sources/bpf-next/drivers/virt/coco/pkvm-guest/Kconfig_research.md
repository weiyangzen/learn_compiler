# Research: sources/bpf-next/drivers/virt/coco/pkvm-guest/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/pkvm-guest/Kconfig`
- Purpose: config entry for Arm pKVM protected guest support.
- Important configuration: `ARM_PKVM_GUEST bool`, depends on `ARM64 && DMA_RESTRICTED_POOL`.
- Integration role: enables guest-side hypercall plumbing for protected guests, including memory share/unshare helpers.
- Study notes: unlike several other coco drivers, this one does not select TSM features.
