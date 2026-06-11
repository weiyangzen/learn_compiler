# Research: sources/bpf-next/drivers/nvdimm/pmem.h

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/pmem.h`
- Purpose: shared PMEM driver definitions, mainly `struct pmem_device`.
- Important symbols/config: `struct pmem_device` fields track physical base, PFN data offset, mapped virtual address, immutable size, trimmed pad, badblocks state, dax device, gendisk, and `dev_pagemap`; declaration of `__pmem_direct_access()`.
- Dependencies/integration: consumed by `pmem.c` and test tooling (`tools/testing/nvdimm` per comment). Also provides `test_and_clear_pmem_poison()` abstraction gated by `CONFIG_MEMORY_FAILURE`.
- Risks/study notes: `data_offset` being non-zero means the namespace hosts a PFN instance; that distinction shapes block capacity and DAX mapping logic elsewhere.
