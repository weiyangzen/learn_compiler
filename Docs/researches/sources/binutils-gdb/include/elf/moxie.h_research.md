# Research: sources/binutils-gdb/include/elf/moxie.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/moxie.h`
- Purpose: Very small Moxie ABI header with only `R_MOXIE_NONE`, `R_MOXIE_32`, and `R_MOXIE_PCREL10`.
- Integration role: Canonical relocation numbering for Moxie backends.
- Risks/study notes: Sparse headers like this are easy to over-interpret; visible ABI surface is tiny, so most semantics must be inferred from backend implementation rather than this file.
