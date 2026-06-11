# Research: sources/bpf-next/lib/devmem_is_allowed.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/devmem_is_allowed.c`
- Purpose: generic `/dev/mem` access policy helper.
- Important symbols: `devmem_is_allowed(unsigned long pfn)`.
- Dependencies/configuration: uses `iomem_is_exclusive()`, `PFN_PHYS()`, and `page_is_ram()`.
- Integration role: permits access only to non-RAM, non-exclusive physical pages; effectively blocks normal RAM and device-exclusive MMIO from `/dev/mem` read/write.
- Risks/study notes: behavior is intentionally stricter than “any mapped physical memory”; the comment states it mimics x86 policy.
