# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.h`
- Purpose/role: shared declarations for PAUTH helpers and the `struct signatures` exchange format.
- Key symbols/deps/risks: `NKEYS`, `struct signatures`, `pac_corruptor()`, and all `key*sign()` prototypes. Integration note: layout of `struct signatures` must stay consistent between `pac.c` and `exec_target.c`.
