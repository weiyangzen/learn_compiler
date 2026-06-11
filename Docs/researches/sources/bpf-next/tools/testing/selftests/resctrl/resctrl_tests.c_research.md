# Research: sources/bpf-next/tools/testing/selftests/resctrl/resctrl_tests.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/resctrl_tests.c`
Purpose: main entrypoint and dispatcher for the resctrl test suite. It parses CLI options, checks environment, selects tests, and runs them under a uniform setup/cleanup model.

Important symbols/configuration: `resctrl_tests[]` registers MBM, MBA, CMT, and CAT variants. CLI flags are `-t` test/group list, `-n` cache bits, `-p` CPU, and `-b` benchmark command. `alloc_fill_buf_param()` interprets the special built-in `fill_buf` benchmark arguments.

Dependencies/integration: depends on nearly every helper layer: vendor detection via `/proc/cpuinfo`, resctrl mount/unmount, signal registration, feature checks, and individual `struct resctrl_test` objects. Emits kselftest plan/results.

Risks: `-b` handling intentionally grabs all remaining argv values and jumps out of option parsing, so ordering matters. The fill-buffer parser forcibly exits on malformed arguments rather than returning errors to caller.

Study notes: a subtle point is that `resctrl_tests[i]->disabled` is mutated globally when `-t` is used; the process assumes a single run configuration.
