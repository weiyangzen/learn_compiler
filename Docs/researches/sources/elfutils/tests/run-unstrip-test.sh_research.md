# Research: sources/elfutils/tests/run-unstrip-test.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-unstrip-test.sh`
Purpose: base harness for recombining stripped files and debuginfo with `unstrip`, including in-place modification. Important checks are `elfcmp --hash-inexact`, relocation-symbol preservation via `tests/elf-print-reloc-syms`, and support for old debuginfo layouts where stripped sections kept original `sh_size`. Integration role is shared unstrip regression coverage; risk is that the historical-compatibility comment documents behavior not directly asserted except via successful recombination.
