# Research: sources/bpf-next/drivers/parisc/hppb.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/hppb.c`
- Purpose: HP-PB (GeckoBoa) bus driver for NOVA/K-Class systems, mainly to discover and register the bus MMIO window.
- Important symbols/config: `struct hppb_card` tracks HPA and claimed MMIO region; `hppb_probe()` appends a new card record, reads `io_io_low/high` from the BC module register layout, and claims the resource with `ccio_request_resource()`.
- Dependencies: parisc hardware IDs, `iommu.h` resource hook, GSC MMIO reads.
- Integration role: lightweight bus-space registrar so downstream devices/resources live under the right MMIO window in the kernel resource tree.
- Risks: uses a simple linked list with no removal path; resource naming is static; functionality is limited to discovery/resource ownership rather than full bus management.
- Study notes: very small file; most meaning comes from how it feeds the resource hierarchy.
