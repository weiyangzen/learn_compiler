# Research: sources/bpf-next/drivers/firmware/efi/libstub/find.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/find.c`
- Purpose: minimal bitmap search helpers for libstub builds.
- Important symbols/config: `FIND_NEXT_BIT` macro, `_find_next_bit()`, `_find_next_zero_bit()`.
- Dependencies: bitmap helpers/macros such as `BITMAP_FIRST_WORD_MASK`, `__ffs`, `BITS_PER_LONG`.
- Integration role: provides small utility functionality for stub code needing bitmap iteration without pulling full generic implementations.
- Risks/study notes: only the two basic variants are present; logic assumes machine-word bitmap layout and careful bounds handling via `size`/`start`.
