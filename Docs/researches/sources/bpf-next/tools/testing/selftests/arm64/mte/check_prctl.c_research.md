# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_prctl.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_prctl.c`
- Purpose/role: validates user ABI for `PR_SET_TAGGED_ADDR_CTRL`/`PR_GET_TAGGED_ADDR_CTRL` across basic MTE modes and optional store-only support.
- Key symbols/deps/risks: `set_mode_test()` gates expectations with `AT_HWCAP2`/`AT_HWCAP3`; `mte_modes[]` is the supported mask table. Integration is purely prctl/auxv-based with `kselftest.h`; study note is that this checks control-plane state only, not memory accesses.
