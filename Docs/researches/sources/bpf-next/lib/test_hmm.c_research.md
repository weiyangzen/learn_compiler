# Research: sources/bpf-next/lib/test_hmm.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_hmm.c`
- Purpose: major HMM test driver exposing a char device that mirrors a process address space, faults pages into a simulated device page table, migrates pages between system and device memory, takes snapshots, and tests exclusivity/device-private or coherent memory.
- Important symbols: core structs `dmirror`, `dmirror_device`, `dmirror_chunk`, `dmirror_bounce`, `dmirror_interval`; IOCTL handlers in `dmirror_fops_unlocked_ioctl()` for `HMM_DMIRROR_*`; memory management paths like `dmirror_fault()`, `dmirror_read/write()`, `dmirror_migrate_to_device/system()`, `dmirror_exclusive()`, snapshot logic, dev_pagemap ops `dmirror_devmem_ops`.
- Dependencies/config: deep integration with `hmm_range_fault`, `mmu_interval_notifier`, `migrate_vma_*`, `dev_pagemap`, `memremap_pages`, zone-device pages, char-device core, and UAPI from `test_hmm_uapi.h`; optional coherent-memory mode is enabled by module params `spm_addr_dev0/1`.
- Integration role: kernel-side reference tester for HMM migration/faulting semantics, including simulated device memory allocation and on-demand migration back to RAM.
- Risks/study notes: this file is concurrency- and lifetime-heavy. The XArray stores raw page pointers without refs and relies on notifier invalidation to keep them fresh. Large-folio handling, fallback from compound to base pages, and dual use of `zone_device_data` are the key design points to study first.
