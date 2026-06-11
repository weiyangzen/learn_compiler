# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.c`
- Purpose/role: inline-assembly wrappers around PAC signing instructions for instruction/data/generic keys.
- Key symbols/deps/risks: `keyia_sign()`, `keyib_sign()`, `keyda_sign()`, `keydb_sign()` use `paciz*`/`pacdz*`; `keyg_sign()` uses `pacga`. These are leaf helpers used across tests and directly expose architectural instruction behavior.
