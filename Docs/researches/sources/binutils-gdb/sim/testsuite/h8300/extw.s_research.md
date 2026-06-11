# Research: sources/binutils-gdb/sim/testsuite/h8300/extw.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/extw.s`
- Purpose/integration: word-width counterpart to `extl.s`, covering `exts.w`/`extu.w` in registers and, on `h8sx`, numerous memory addressing modes.
- Important symbols/deps: `.data` words `pos` and `neg` are mutated and sometimes restored; uses `test_h_gr32` to verify that only the low 16 bits change within `er0`.
- Risks/study notes: similar inter-test data dependency pattern as `extl.s`; if debugging failures, restore sequencing around `neg` matters because later `extu` cases assume prior sign-extension already occurred.
