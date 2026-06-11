# Research: sources/bpf-next/tools/testing/selftests/openat2/helpers.h

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/helpers.h`
Purpose: shared ABI definitions and fatal-check macros for the openat2 test directory. Important symbols/configuration: fallback `__NR_openat2`, local `struct open_how`, `OPEN_HOW_SIZE_VER0`, `RESOLVE_*` constants, `E_*` wrapper macros, `E_assert`, and the `openat2_supported` global. Dependencies/integration: bridges older libc/kernel header gaps while depending on `kselftest.h`; other openat2 tests treat this header as the contract for syscall signatures and expected flag space. Risks/study notes: local ABI duplication must stay aligned with kernel UAPI; the comments note semantic constraints (`mode`, unknown `flags`, `resolve`) that are explicitly tested elsewhere.
