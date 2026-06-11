# Research: sources/bpf-next/arch/riscv/lib/error-inject.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/error-inject.c`
- Purpose and integration: tiny arch hook for function error injection, redirecting execution to the return address.
- Key symbols/config/deps/risks: `override_function_with_return()` calls `instruction_pointer_set(regs, regs->ra)` and is marked `NOKPROBE_SYMBOL`. ABI-wise it assumes standard RISC-V `ra` return linkage.
