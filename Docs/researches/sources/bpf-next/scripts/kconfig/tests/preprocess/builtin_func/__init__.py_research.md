# Research: sources/bpf-next/scripts/kconfig/tests/preprocess/builtin_func/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/preprocess/builtin_func/__init__.py`
Purpose: assert built-in preprocessor functions produce expected stdout/stderr while parsing succeeds. Key logic: `oldaskconfig()` returns 0, stdout contains `expected_stdout`, stderr matches `expected_stderr`. Dependencies: harness and preprocessing layer. Integration role: regression coverage for both side-effecting and pure-expansion built-ins. Risks/study notes: stderr uses exact match, so filename/line formatting is part of the contract.
