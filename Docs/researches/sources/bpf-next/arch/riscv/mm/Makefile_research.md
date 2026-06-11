# Research: sources/bpf-next/arch/riscv/mm/Makefile

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/Makefile`
- Purpose and integration: build manifest for RISC-V MMU/memory-management sources, with special CFLAGS for early init code and config-gated object lists.
- Key symbols/config/deps/risks: `init.o` is forced to `-mcmodel=medany`, optionally `-fno-pie`, and excludes ftrace/KASAN instrumentation where early boot constraints require it. Study this with `init.c`: the build flags are part of correctness, not just optimization.
