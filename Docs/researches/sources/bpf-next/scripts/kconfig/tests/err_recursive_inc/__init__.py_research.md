# Research: sources/bpf-next/scripts/kconfig/tests/err_recursive_inc/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/err_recursive_inc/__init__.py`
Purpose: assert recursive inclusion fails with diagnostics. Key logic: `oldaskconfig()` must return non-zero and stderr contain `expected_stderr`. Dependencies: test harness and include-tracking/parser behavior. Integration role: negative test for source-graph cycle handling. Risks/study notes: exact included-file topology is not visible in this prompt.
