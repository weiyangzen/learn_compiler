# Research: sources/bpf-next/tools/testing/selftests/riscv/cfi/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/Makefile`
Purpose: conditionally builds the RISC-V CFI/shadow-stack selftest only when the toolchain supports the required ISA extensions and `-fcf-protection`.

Important symbols/configuration: `CFLAGS` adds `-march=rv64gc_zicfilp_zicfiss -fcf-protection=full`; the conditional shell compile probe decides whether to define `TEST_GEN_PROGS := cfitests`. Uses `gcc` explicitly in the default `cc` case to improve extension probing.

Dependencies/integration: includes `../../lib.mk`; if unsupported, prints a skip message during make evaluation.

Risks: build gating is toolchain-driven, not kernel-driven, so runtime support is still checked in code. The compile probe uses `/dev/null` and may behave differently across compilers.

Study notes: this Makefile is doing ABI/tooling qualification, not just compilation.
