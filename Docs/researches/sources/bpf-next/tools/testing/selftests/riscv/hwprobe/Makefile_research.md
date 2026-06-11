# Research: sources/bpf-next/tools/testing/selftests/riscv/hwprobe/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/hwprobe/Makefile`
Purpose: builds three static RISC-V hwprobe-related tests plus the shared syscall stub assembly.

Important symbols/configuration: `TEST_GEN_PROGS := hwprobe cbo which-cpus`; explicit static link rules combine each C file with `sys_hwprobe.S`.

Dependencies/integration: uses `../../lib.mk` and `tools/include`. The syscall shim is shared rather than relying on libc support.

Risks: like the ABI Makefile, static linking increases toolchain requirements.

Study notes: the visible hwprobe subset is tightly focused on syscall ABI and instruction/CPU capability discovery.
