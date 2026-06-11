# Research: sources/bpf-next/lib/tests/stackinit_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/stackinit_kunit.c`
- Purpose: validates compiler-driven automatic stack initialization and related legacy structleak-style protections by trying to exfiltrate uninitialized stack bytes.
- Important symbols: macro framework `DEFINE_TEST`/`DEFINE_TEST_DRIVER`; shared `check_buf`, `fill_start/target_start`, `fill_size/target_size`; many generated tests across scalars, arrays, structs, unions, and initialization styles.
- Dependencies/config: KUnit, compiler behavior, and config gates such as `CONFIG_INIT_STACK_NONE`; comments mention usage with `CONFIG_INIT_STACK_ALL_ZERO=y`.
- Integration role: each generated leaf function optionally fills a stack object with `FILL_BYTE`, then re-enters without fill and copies object bytes into `check_buf`; driver checks that no old fill pattern leaks out and that fill/target ranges align between calls.
- Risks/study notes: suite encodes expected failures/skips (`XFAIL`, `USER_PASS`, `BYREF_PASS`, `STRONG_PASS`) based on config/compiler limitations; it is intentionally sensitive to stack layout and optimizer behavior, so portability quirks are part of the test design.
