# Research: sources/elfutils/src/elfcmp.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/elfcmp.c`
Purpose: compares two ELF files for semantic equality of relevant content, ignoring strip-removable sections and supporting a few relaxed comparison modes.

Important symbols/configuration:
- CLI flags: `quiet`, `verbose`, `gaps`, `hash_inexact`, `ignore_build_id`.
- `open_file()`: opens ELF and matching backend (`Ebl`) for strip/copy-reloc logic.
- Main comparison phases:
  1. compare ELF header / counts / important sections;
  2. optionally compare uncovered loadable-segment gaps.
- `search_for_copy_reloc()`: special-case symbol-size differences for undefined symbols referenced by copy relocations.
- `hash_content_equivalent()`: treats `SHT_HASH` bucket permutations as equal when `--hash-inexact` is enabled.
- `regioncompare()`: sorts section-covered regions for gap analysis.

Dependencies/integration:
- Uses `libelf`, `gelf`, and `libebl` backend helpers such as `ebl_section_strip_p()` and `ebl_copy_reloc_p()`.
- Includes internal headers `elf-knowledge.h` and `libeblP.h`, so this tool is closely tied to elfutils internals rather than only public APIs.

Risks:
- Section comparison expects important sections in matching order; reordered-but-equivalent layouts will fail in many cases.
- `regioncompare()` never returns `0`, even for equal `from` values, which is acceptable for many qsort uses but is not a strict comparator.
- Gap comparison logic is sensitive to section/segment mapping assumptions and only runs in `gaps_match` mode.
- Quiet mode still uses exit status only; debugging actual mismatches then requires rerun without `-q`.

Study notes:
- This is a semantic comparator, not a bytewise comparator.
- Special handling for notes and symbol tables shows where ELF equivalence is subtle: build IDs, copy relocations, and SysV hash bucket ordering.
