# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/hwprobe.c`
Purpose: basic syscall sanity test for `riscv_hwprobe`, including known/unknown keys and CPU set argument validation.

Important symbols/configuration: fixed plan of 5 tests; initializes eight probe pairs with keys `0..7` to inspect base behavior. Verifies unknown keys are rewritten to `-1` without blocking other elements.

Dependencies/integration: uses `riscv_hwprobe()` from the assembly shim and `kselftest.h`.

Risks: the fake CPU set trick (`cpus = -1`) assumes the kernel treats one-word all-ones as a valid set for size 1.

Study notes: this is the minimal ABI compliance test; more feature-rich behavior lives in `cbo.c` and `which-cpus.c`.
