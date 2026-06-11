# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/which-cpus.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/which-cpus.c`
Purpose: tests the `RISCV_HWPROBE_WHICH_CPUS` flag and also serves as a small CLI to print CPUs matching arbitrary probe pairs.

Important symbols/configuration: `help()`, `print_cpulist()`, and `do_which_cpus()` implement the utility mode; the default test mode uses a 7-test kselftest plan. It compares full-system vs current-affinity behavior and validates error cases.

Dependencies/integration: depends on `riscv_hwprobe()`, `cpu_set_t`, `sysconf(_SC_NPROCESSORS_ONLN)`, and probe key constants.

Risks: CLI mode uses `assert()` heavily, so malformed user input aborts instead of reporting friendly errors. `print_cpulist()` manually compresses ranges and is sensitive to CPU set iteration correctness.

Study notes: this file is both a selftest and a debugging tool for hwprobe selectors.
