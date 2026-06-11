# Research: sources/bpf-next/tools/testing/selftests/x86/test_FCOMI.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/test_FCOMI.c`
Purpose: validates `fcomi/fucomi/fcomip/fucomip` flag results and `FE_INVALID` behavior, including qNaN and sNaN handling. Important symbols: global result slots, NaN payload fixtures (`qnan`, `snan80`), test helpers `test*()`, and `ARITH` flag mask. Dependencies/integration: uses `fenv.h` exception-state APIs plus extensive inline x87 asm. Risks/study notes: comments note that loading 32-bit sNaN changes it to qNaN in 80-bit registers, so the test uses a handcrafted 80-bit NaN; that detail is essential to understanding why `fldt snan80` is used.
