# Research: sources/bpf-next/scripts/kconfig/tests/err_recursive_dep/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/err_recursive_dep/__init__.py`
Purpose: assert recursive dependencies are fatal and diagnosed. Key logic: `oldaskconfig()` must exit `1` and stderr must contain `expected_stderr`. Dependencies: harness plus recursive-dependency fixture. Integration role: validates both failure status and human-readable diagnostic path printing. Risks/study notes: stderr matching couples the test to message wording/order from `sym_check_print_recursive()`.
