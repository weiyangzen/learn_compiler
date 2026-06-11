# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/exec_target.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/exec_target.c`
- Purpose/role: tiny worker process used by `pac.c` to sign one value after `exec()`, so tests can compare PAC keys across exec boundaries.
- Key symbols/deps/risks: reads a `size_t` from stdin, uses `getauxval(AT_HWCAP)` to gate `HWCAP_PACA`/`HWCAP_PACG`, writes a filled `struct signatures` to stdout. Integration role is intentional process separation; study note is that it keeps worker logic minimal so `exec()` semantics, not extra code, dominate.
