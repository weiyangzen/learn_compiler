# Research: sources/bpf-next/arch/riscv/errata/thead/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/thead/Makefile`
Purpose: T-Head errata build rules with extra early-boot instrumentation suppression.

Important symbols/configuration: `-mcmodel=medany` for early alternatives; strips `CC_FLAGS_FTRACE` from `errata.o` when ftrace enabled; disables KASAN sanitization when needed; builds `errata.o`.

Dependencies/integration: reflects that T-Head errata code may run extremely early and cannot tolerate some instrumentation.

Risks: compile-flag mismatches here could make early patch code unsafe or recursive.

Study notes: this is the most defensive errata Makefile among the vendor subtrees shown.
