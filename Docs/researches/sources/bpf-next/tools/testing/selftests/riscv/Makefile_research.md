# Research: sources/bpf-next/tools/testing/selftests/riscv/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/Makefile`
Purpose: top-level RISC-V selftests dispatcher that delegates build/install/run to architecture subdirectories only when building on RISC-V.

Important symbols/configuration: `RISCV_SUBTARGETS ?= abi hwprobe mm sigreturn vector cfi` when `ARCH` matches `riscv`; otherwise empty. Exports `CFLAGS` and `top_srcdir`, and loops through subdirs for `all`, `install`, `run_tests`, `emit_tests`, and `clean`.

Dependencies/integration: relies on each subdirectory having its own Makefile and on kselftest’s `lib.mk` conventions.

Risks: non-RISC-V hosts silently skip subtargets, which is intended but can mask misconfiguration if the caller expected cross-builds without setting `ARCH`/toolchain.

Study notes: this file is pure orchestration; architecture gating happens here, not in each child Makefile.
