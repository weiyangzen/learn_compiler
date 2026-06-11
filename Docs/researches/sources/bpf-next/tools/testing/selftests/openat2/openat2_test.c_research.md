# Research: sources/bpf-next/tools/testing/selftests/openat2/openat2_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/openat2_test.c`
Purpose: validates `openat2(2)` struct-size/forward-compat rules and flag validation behavior. Important symbols: `struct open_how_ext`, `test_openat2_struct()`, `test_openat2_flags()`, hardcoded `O_LARGEFILE` workaround, and compile-time counts `NUM_OPENAT2_STRUCT_TESTS` / `NUM_OPENAT2_FLAG_TESTS`. Dependencies/integration: consumes `helpers.[ch]`, kselftest result APIs, `fcntl(F_GETFL/F_GETFD)` for flag verification, and the constructor-populated `openat2_supported` gate. Risks/study notes: misalignment cases intentionally exercise usercopy zero-checking semantics, and flag verification compensates for libc/kernel presentation quirks (`O_CLOEXEC`, `O_CREAT`, `O_LARGEFILE`).
