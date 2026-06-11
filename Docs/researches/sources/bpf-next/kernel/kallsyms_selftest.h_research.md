# Research: sources/bpf-next/kernel/kallsyms_selftest.h

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kallsyms_selftest.h`
- Purpose: exposes the selftest-only symbols that the kallsyms selftest expects to find through normal symbol lookup.
- Important symbols/configuration: exported declarations for `kallsyms_test_var_*` and `kallsyms_test_func*()`.
- Dependencies: paired with definitions in `kallsyms_selftest.c`.
- Integration role: provides stable lookup targets spanning function, weak function, BSS, and data cases.
- Risks: none beyond keeping declarations aligned with the selftest source.
- Study notes: the header exists mainly to keep these symbols externally visible and named predictably for lookup tests.
