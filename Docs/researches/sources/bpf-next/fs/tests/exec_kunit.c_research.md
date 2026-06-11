# Research: sources/bpf-next/fs/tests/exec_kunit.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/tests/exec_kunit.c`
- Purpose: KUnit tests for `bprm_stack_limits()`.
- Important symbols: table-driven `bprm_stack_limits_results[]` covers negative counts, `MAX_ARG_STRINGS`, 32-bit overflow-style cases, RLIMIT-derived arg space, and `_STK_LIM` / `ARG_MAX` boundary behavior; `exec_test_bprm_stack_limits()` validates return code and `argmin`.
- Dependencies: KUnit, `struct linux_binprm`, MMU config guards, exec constants/macros.
- Integration role: protects argument/environment sizing logic in exec against overflow and off-by-one regressions.
- Risks: some expectations are `CONFIG_MMU`-dependent; on non-MMU builds `argmin` checks are skipped.
- Study notes: this is a strong spec for the arithmetic rules in `bprm_stack_limits()`.
