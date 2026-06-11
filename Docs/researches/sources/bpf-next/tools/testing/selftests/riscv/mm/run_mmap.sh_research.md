# Research: sources/bpf-next/tools/testing/selftests/riscv/mm/run_mmap.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/mm/run_mmap.sh`
Purpose: wrapper that runs the two mmap layout tests under different stack limits to force different kernel mmap policies.

Important symbols/configuration: saves `original_stack_limit`, runs `./mmap_default`, sets `ulimit -s unlimited`, runs `./mmap_bottomup`, and restores the previous limit.

Dependencies/integration: standalone shell test invoked by kselftest.

Risks: assumes the shell supports `ulimit -s` and that restoring the exact original value is valid in the current environment.

Study notes: the script is the actual test orchestrator; the C programs only assert outcomes.
