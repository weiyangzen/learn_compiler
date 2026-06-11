# Research: sources/bpf-next/tools/testing/selftests/riscv/abi/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/abi/Makefile`
Purpose: builds the RISC-V ABI pointer masking test as a static binary.

Important symbols/configuration: `TEST_GEN_PROGS := pointer_masking`; explicit rule links `pointer_masking.c` with `-static`; includes `../../lib.mk`.

Dependencies/integration: uses `$(top_srcdir)/tools/include` and standard kselftest build flow.

Risks: static linking can fail on toolchains lacking static libc pieces, but that is a build-environment issue rather than code logic.

Study notes: the explicit link rule suggests the test wants minimal runtime/environment variation.
