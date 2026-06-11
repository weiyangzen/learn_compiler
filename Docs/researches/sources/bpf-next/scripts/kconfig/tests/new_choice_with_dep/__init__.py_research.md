# Research: sources/bpf-next/scripts/kconfig/tests/new_choice_with_dep/__init__.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/new_choice_with_dep/__init__.py`
Purpose: verify `oldconfig` prompts for newly visible choice values. Key logic: runs `oldconfig('config', 'y')` and checks stdout against `expected_stdout`. Dependencies: harness and interactive prompt flow. Integration role: regression coverage for prompt sequencing after dynamic visibility changes. Risks/study notes: particularly sensitive to frontend prompt formatting/order.
