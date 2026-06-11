# Research: sources/binutils-gdb/gold/testsuite/x86_64_overflow_pc32.s

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_overflow_pc32.s`
- Purpose: assembly input for provoking relocation-overflow diagnostics.
- Important symbols/configuration: `.data` defines hidden global `foo` and local label `local`; function `bar` emits `lea foo(%rip), %rax` and `lea local(%rip), %rax`.
- Dependencies: x86-64 PC-relative relocation generation for `lea`.
- Integration role: supplies relocations that the harness expects gold to reject with an overflow error under the test’s link layout.
- Risks: the actual overflowing distance is not visible here; the test depends on external linker script/setup.
- Study notes: the mixed global/local references imply the test is about overflow handling, not symbol visibility.
