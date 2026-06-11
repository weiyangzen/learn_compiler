# Research: sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cap_helpers.c`
- Purpose: userspace capability helpers to temporarily enable or disable effective capabilities without depending on libcap headers/libraries.
- Important symbols: direct declarations of `capget()` / `capset()`, `cap_enable_effective()`, `cap_disable_effective()`.
- Dependencies/integration: uses Linux capability structs from `cap_helpers.h`.
- Risks/study notes: only the effective set is manipulated; permitted/inheritable sets are untouched. Old effective masks can optionally be returned for restoration by caller code.
