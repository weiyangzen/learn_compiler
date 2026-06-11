# Research: sources/elfutils/tests/strip-reloc-subr.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/strip-reloc-subr.sh`
Purpose: shared shell subroutine for testing `strip --reloc-debug-sections` and `--reloc-debug-sections-only`. Important logic in `runtest()` compares stripped outputs with and without relocated debug sections via `elfcmp`, checks debug-file size expectations differ only for `ET_REL`, normalizes `readelf -N -w` output by removing “DWARF section” lines, and then verifies in-place relocation-only rewriting reproduces the alternate debug file exactly. Integration role is correctness and space-saving coverage for relocated debug-section mode; risk is dependence on file-size heuristics and the assumption that non-offset textual DWARF dumps should match byte-for-byte.
