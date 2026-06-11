# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_extern.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_extern.c`
- Purpose: table-driven verifier for CO-RE extern/kconfig handling. Each `test_case` supplies synthetic `.kconfig` text, expected decoded values in `test_core_extern__data`, and whether load should fail.
- Dependencies/integration: uses `test_core_extern.skel.h`, `uname()`-derived kernel version, and repeated open/load/attach cycles with `bpf_object_open_opts.kconfig`. Risks/study notes: coverage spans tristate/bool/string/integer parsing edge cases; validation compares raw 64-bit slots, so struct layout consistency is essential.
