# Research: sources/bpf-next/scripts/kconfig/tests/new_choice_with_dep/Kconfig

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/new_choice_with_dep/Kconfig`
Purpose: fixture for newly visible choice members and dependent choices during `oldconfig`. Key configuration: new `A`, first choice depends on `A`, second choice has member `CHOICE_F depends on A`. Dependencies: choice prompting and visibility updates in `symbol.c`/text frontend. Integration role: exercises whether newly visible choices are asked when a preceding answer enables them. Risks/study notes: comments explicitly describe the user-interaction expectation, not just final config state.
