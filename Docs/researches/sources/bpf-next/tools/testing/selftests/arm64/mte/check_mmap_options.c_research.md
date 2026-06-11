# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_mmap_options.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_mmap_options.c`
- Purpose/role: exhaustive arm64 MTE selftest for `mmap`/`mprotect`-based anonymous and file mappings, validating overflow/underflow tag faults, optional address-tag exposure, store-only mode, and behavior when trying to clear `PROT_MTE`.
- Key symbols/deps/risks: `check_mte_memory()` is the core fault oracle; `check_anonymous_memory_mapping()`, `check_file_memory_mapping()`, and `check_clear_prot_mte_flag()` drive allocation variants via `mte_common_util.*`; `test_cases[]` is the matrix. Risks are heavy dependence on global signal/fault state and very large scenario count, which can hide failures behind setup/skip logic rather than per-case isolation.
