# Research: sources/elfutils/tests/run-next-cfi.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-next-cfi.sh`
Purpose: validates CFI section iteration over `.eh_frame` and `.debug_frame` on multiple architectures.

Important symbols/configuration: fixtures for x86, ARM, AArch64, PPC32, PPC64; expected output lists CIE/FDE offsets and augmentation strings.

Dependencies/integration: depends on `next_cfi`, architecture-specific fixtures, and `test-subr.sh`. Integration role is explicit coverage for `dwarf_next_cfi` traversal and section parsing across ABIs.

Risks/study notes: offsets and augmentation strings are exact, so fixture drift breaks the test. Good study material for architecture-specific CFI layout differences, especially dual-CIE patterns on PPC64.
