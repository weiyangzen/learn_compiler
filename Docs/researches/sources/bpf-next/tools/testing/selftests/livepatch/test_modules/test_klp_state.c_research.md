# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_state.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_state.c`
- Purpose: livepatch module demonstrating state allocation and restoration for `console_loglevel`, version 1 without migration support.
- Key symbols: `CONSOLE_LOGLEVEL_STATE`, version `1`, `klp_get_state(&patch, ...)`, callbacks allocating/freeing state and modifying `console_loglevel`.
- Dependencies: livepatch state API, printk globals, slab allocation.
- Integration role: baseline stateful patch used in compatibility and teardown tests.
- Risks/study notes: `.replace = true` indicates cumulative-state semantics matter. Version 1 intentionally cannot cooperate with prior state owners.
