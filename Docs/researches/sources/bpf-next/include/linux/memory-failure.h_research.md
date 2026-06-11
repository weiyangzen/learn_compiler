# Research: sources/bpf-next/include/linux/memory-failure.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memory-failure.h`
Defines `struct pfn_address_space`, which links a PFN interval tree entry to an `address_space` and a PFN-to-offset translator callback for memory-failure handling. The exported API is just register/unregister, gated by `CONFIG_MEMORY_FAILURE`.
Integration role is to let nonstandard PFN-backed mappings participate in generic machine-check / hwpoison workflows. Main risk is incomplete registration: without correct interval coverage and `pfn_to_vma_pgoff()`, userspace notification/recovery for those PFNs will be wrong or unavailable.
