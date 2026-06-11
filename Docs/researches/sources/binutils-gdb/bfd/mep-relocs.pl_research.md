# Research: sources/binutils-gdb/bfd/mep-relocs.pl

Source group: `group-000142-803782f022a4`
Grouped report: `Docs/researches/groups/group-000142-803782f022a4_research.md`

## `sources/binutils-gdb/bfd/mep-relocs.pl`
- Purpose: repository maintenance/codegen script for Toshiba MeP relocations. It scans `include/elf/mep.h`, renumbers relocation IDs, and regenerates related enum/howto/mapping/apply code in BFD sources.
- Important symbols/config:
  - Repository discovery loop walks upward until `include/elf/mep.h` and `bfd/reloc.c` exist.
  - Parsing logic extracts `RELOC_NUMBER(...)` entries plus comment metadata into `@relocs`, `@pattern`, `@sign`, `@attrs`.
  - `mask2shifts` converts bit-pattern strings into bit width, left/right shifts, masks, and inverse masks.
  - `emit_howto` generates `MEPREL(...)` table entries.
  - `emit_apply` generates relocation application switch cases, including overflow checks and `tp-rel`/`gp-rel` adjustments.
  - `redo_file` replaces marked regions in target files; `swapfile` preserves `.save`, creates `.old`, and only updates on content change.
- Dependencies:
  - Perl runtime and a checked-out binutils tree with expected paths and marker comments in `bfd/reloc.c` and `bfd/elf32-mep.c`.
  - Shell `cp` via `system`.
- Integration role:
  - Keeps relocation enum numbering and generated BFD handling code synchronized with the authoritative relocation list/comments in `include/elf/mep.h`.
  - This is a developer tool, not runtime code.
- Risks:
  - Regex/comment-format driven; small format changes in `mep.h` or marker blocks can silently break generation.
  - It actively renumbers relocation values, which is dangerous if ABI numbering must remain stable; the file itself notes this should become verification-only later.
  - In-place file swapping with `.old`/`.save` is simple but not transactional.
- Study notes:
  - Relocation semantics are encoded in comments: bit pattern, signedness, and attributes drive code generation.
  - The generator starts from relocation index `2`, implying reserved early entries are intentionally skipped.
