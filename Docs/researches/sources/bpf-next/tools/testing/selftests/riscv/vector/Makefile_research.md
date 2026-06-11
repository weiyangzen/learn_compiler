# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/Makefile`
Purpose: builds the RISC-V vector selftest suite, including normal binaries, nolibc exec tests, and shared helper objects.

Important symbols/configuration: `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_GEN_LIBS`, and `TEST_GEN_OBJ`; explicit rules build `sys_hwprobe.o` and `v_helpers.o` once and link several binaries statically. Nolibc binaries are compiled with `-nostdlib` and explicit `nolibc.h`.

Dependencies/integration: includes `../../lib.mk`; reuses the hwprobe syscall assembly from the sibling directory.

Risks: many binaries rely on static/nolibc builds and exact local relative paths like `./vstate_exec_nolibc`. Build and runtime environments must preserve that structure.

Study notes: this directory tests vector state across exec, prctl, ptrace, and initialization.
