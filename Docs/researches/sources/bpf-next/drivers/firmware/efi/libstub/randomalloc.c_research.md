# Research: sources/bpf-next/drivers/firmware/efi/libstub/randomalloc.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/randomalloc.c`
- Purpose: pick a random suitable physical allocation slot from EFI conventional memory.
- Important symbols/config: `get_entry_num_slots()`, `MD_NUM_SLOTS(md)`, `efi_random_alloc()`.
- Dependencies: memory map retrieval, alignment helpers, `ilog2`, soft-reserve policy, direct `allocate_pages`.
- Integration role: used by KASLR and zboot image placement to randomize physical load addresses within firmware-reported memory.
- Risks/study notes: reuses `virt_addr` field of memory descriptors as temporary slot storage; prefers mirrored (`EFI_MEMORY_MORE_RELIABLE`) memory if any exists; `random_seed==0` degenerates to first-slot behavior.
