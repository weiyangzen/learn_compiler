# Research: sources/bpf-next/scripts/kconfig/tests/preprocess/circular_expansion/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/preprocess/circular_expansion/__init__.py`
Purpose: assert circular variable expansion fails with the expected error. Key logic: `oldaskconfig()` must be non-zero and stderr exactly match `expected_stderr`. Dependencies: harness and preprocessor error path. Integration role: guards against infinite recursion or vague diagnostics. Risks/study notes: exact stderr matching anchors wording from `pperror()`.
