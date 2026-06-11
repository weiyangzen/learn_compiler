# Research: sources/bpf-next/drivers/firmware/efi/libstub/unaccepted_memory.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/unaccepted_memory.c`
- Purpose: create and maintain the EFI unaccepted-memory bitmap/config table and accept memory ranges on demand.
- Important symbols/config: global `unaccepted_table`, `allocate_unaccepted_bitmap()`, `process_unaccepted_memory()`, `accept_memory()`.
- Dependencies: EFI config tables, bitmap helpers, arch hook `arch_accept_memory()`.
- Integration role: bridges EFI `EFI_UNACCEPTED_MEMORY` descriptors to later kernel acceptance logic, especially for confidential-computing style memory acceptance.
- Risks/study notes: bitmap tracks memory at `EFI_UNACCEPTED_UNIT_SIZE` granularity only, so small/unaligned edges are accepted eagerly; code assumes config table version 1.
