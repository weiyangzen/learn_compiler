# Research: sources/bpf-next/tools/testing/selftests/mm/pkey-helpers.h

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pkey-helpers.h`
Purpose: common userspace support layer for all pkey selftests, including debug printing, assertions, syscall wrappers, arch dispatch, and shadow-register checking. Important symbols are `pkey_assert`, `sigsafe_printf`, `read_pkey_reg()/write_pkey_reg()`, `kernel_has_pkeys()`, `is_pkeys_supported()`, and the arch include switch that pulls in `pkey-x86.h`, `pkey-powerpc.h`, or `pkey-arm64.h`. Dependencies are `kselftest.h`, Linux mman/types headers, and globals implemented in `protection_keys.c`/`pkey_util.c` such as `shadow_pkey_reg`, `test_nr`, `iteration_nr`, and `dprint_in_signal`. Study notes: this header is the API contract between generic test logic and arch-specific register encodings; the shadow register assertions make register drift bugs very visible.
