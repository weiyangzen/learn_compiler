# Research: sources/bpf-next/arch/arm/probes/kprobes/test-core.h

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/test-core.h`
- Purpose: macro framework and data layout definitions for building inline-assembly test cases.
- Important symbols/config: `TEST_FLAG_*`, `TEST_MEMORY_SIZE`, `struct test_arg*` layouts, `TESTCASE_START/END`, large family of `TEST_*` convenience macros, `PSR_IGNORE_BITS`, constant test values like `VAL1`, `HH1`.
- Dependencies: compile-time ISA mode via `CONFIG_THUMB2_KERNEL`; macros assume the runtime harness in `test-core.c`.
- Integration role: every ARM/Thumb test file uses these macros to encode arguments, expected support state, branch layouts, and inline data consumed by `kprobes_test_case_start()`.
- Risks: macro expansion is nontrivial and tightly coupled to label conventions (`50`, `1`, `2`, `99`); offset/layout mismatches would break the harness silently.
- Study notes: this file is effectively a DSL for specifying instruction tests; reading macro expansions alongside `test-core.c` clarifies the control flow.
