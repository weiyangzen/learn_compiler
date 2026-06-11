# Research: sources/bpf-next/arch/riscv/errata/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/Makefile`
Purpose: top-level build rules for RISC-V errata handling, including special early-boot compile constraints.

Important symbols/configuration: under `CONFIG_RELOCATABLE`, forces `-fno-pie -mcmodel=medany`; disables fortify for `RISCV_ALTERNATIVE_EARLY`; recurses into `andes/`, `mips/`, `sifive/`, `thead/` by config.

Dependencies/integration: tied to alternative patching framework and early boot environment before GOT/setup is available.

Risks: compile flags here are boot-critical; wrong PIC/fortify behavior can break early alternative parsing/patching.

Study notes: this file explains why errata objects diverge from normal arch-wide PIE policy.
