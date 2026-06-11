# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.c`
- Purpose/role: shared MTE test runtime for signal handling, tagged memory allocation/free, tag manipulation, mode switching, and environment save/restore.
- Key symbols/deps/risks: global state lives in `cur_mte_cxt`, `mtefar_support`, `mtestonly_support`; `mte_default_handler()` validates `SEGV_MTESERR`/`SEGV_MTEAERR` against a prepared trigger window; allocators wrap `mmap`, `mprotect`, file setup, and assembly helpers from `mte_helper.S`. Risk: `create_temp_file()` returns `0` on failure while many callers test for `-1`, a visible API mismatch.
