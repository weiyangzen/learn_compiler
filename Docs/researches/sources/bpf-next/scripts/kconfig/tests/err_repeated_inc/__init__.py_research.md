# Research: sources/bpf-next/scripts/kconfig/tests/err_repeated_inc/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/err_repeated_inc/__init__.py`
Purpose: assert repeated inclusion is rejected. Key logic: `oldaskconfig()` non-zero and stderr contains `expected_stderr`. Dependencies: harness and include-tracking logic. Integration role: regression test for duplicate-source diagnostics. Risks/study notes: like the recursive-include case, message content depends on unseen include topology.
