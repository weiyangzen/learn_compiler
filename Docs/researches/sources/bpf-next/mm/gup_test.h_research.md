# Research: sources/bpf-next/mm/gup_test.h

Source group: `group-003998-d2ae324aec4a`
Grouped report: `Docs/researches/groups/group-003998-d2ae324aec4a_research.md`

## `sources/bpf-next/mm/gup_test.h`
- Purpose: userspace/kernel ioctl ABI for the GUP test interface.
- Important symbols: ioctl numbers `GUP_FAST_BENCHMARK`, `PIN_FAST_BENCHMARK`, `PIN_LONGTERM_BENCHMARK`, `GUP_BASIC_TEST`, `PIN_BASIC_TEST`, `DUMP_USER_PAGES_TEST`, and the persistent long-term test ioctls; `struct gup_test` carries timing, address/size, flags, and page-selection metadata; `struct pin_longterm_test` carries the persistent pin request.
- Configuration/ABI notes: fixed-width `__u*` fields make the layout explicit; `which_pages[]` is intentionally 1-based, with zero meaning “ignore this slot”.
- Dependencies/integration: included by `gup_test.c` and intended for matching userspace tooling/selftests that issue these ioctls against the debugfs file.
- Risks: no version field or reserved-extension scheme is visible here, so ABI evolution has to preserve structure layout carefully; callers must pass page-aligned ranges where required by the implementation.
- Study notes: `gup_flags` and `test_flags` are passed through mostly verbatim, so understanding valid `FOLL_*` combinations requires reading `mm/gup.c`, not just this header.
