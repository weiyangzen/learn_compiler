# Research: sources/bpf-next/lib/tests/longest_symbol_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/longest_symbol_kunit.c`
- Purpose: verifies kernel support for a maximum-length symbol name and that the symbol remains callable and discoverable through kallsyms.
- Important symbols: macro cascade `DI/DDI/...` creates `LONGEST_SYM_NAME`; `_Static_assert(sizeof(__stringify(LONGEST_SYM_NAME)) == KSYM_NAME_LEN)` enforces compile-time length; tests are `test_longest_symbol` and `test_longest_symbol_kallsyms`.
- Dependencies/config: uses KUnit, kprobes, and kallsyms; file header documents required Kconfig knobs such as `CONFIG_KPROBES=y` and `CONFIG_MODULES=y`.
- Integration role: first test calls the generated symbol directly; second resolves `kallsyms_lookup_name` indirectly via a kprobe, then looks up the long symbol by stringified name and invokes it.
- Risks/study notes: kallsyms test depends on kprobe registration succeeding and on `kallsyms_lookup_name` being reachable that way; failure path calls `KUNIT_FAIL` immediately.
