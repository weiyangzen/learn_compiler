# Research: sources/bpf-next/arch/xtensa/lib/memcopy.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/memcopy.S`
- Purpose: architecture-optimized `memcpy` and `memmove`, including aligned, unaligned, and backward-copy overlap cases.
- Key symbols/config: `__memcpy`/`memcpy` align destination, use 16-byte unrolled loops, and exploit `__src_b` for unaligned-source word synthesis; `__memmove` reuses the same structure in reverse. Comments note IRAM/IROM special handling is still a FIXME.
- Dependencies/integration: fundamental libc-like kernel routines exported to modules; relies on Xtensa loop and source-align instructions.
- Risks/study notes: highly performance-tuned and branch-structured for common alignment cases. Overlap correctness lives only in the backward memmove half, so study the split between `.Lcommon` and `.Lmovecommon`.
