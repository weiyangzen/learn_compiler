# Research: sources/bpf-next/io_uring/filetable.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/filetable.h`
- Purpose: file-table declarations plus inline metadata packing helpers.
- Important symbols: bitmap set/clear helpers, slot flag encoding masks (`FFS_*`), `io_slot_file()`, `io_fixed_file_set()`, and `io_file_table_set_alloc_range()`.
- Integration: packs small file capability flags into low bits of `node->file_ptr`, so callers must use helpers instead of raw pointer access.
- Risks/study notes: low-bit pointer tagging assumes alignment; the helpers encode `REQ_F_SUPPORT_NOWAIT`-related state into the fixed-file slot.
