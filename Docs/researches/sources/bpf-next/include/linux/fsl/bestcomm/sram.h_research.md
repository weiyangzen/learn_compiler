# Research: sources/bpf-next/include/linux/fsl/bestcomm/sram.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/bestcomm/sram.h`
Purpose: SRAM allocator/address-translation layer used by BestComm.
Key symbols/config: `struct bcom_sram`, global `bcom_sram`, init/cleanup/allocation APIs, and inline VA<->PA conversions.
Dependencies/integration: depends on `rheap`, MMU definitions, and device-tree SRAM node setup; used by BestComm engine/task-image storage.
Risks/study notes: global singleton design means callers rely on prior init. Address translation assumes allocations are within the managed SRAM window only.
