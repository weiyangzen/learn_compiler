# Research: sources/bpf-next/arch/riscv/include/asm/archrandom.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/archrandom.h`
Defines RISC-V arch random-seed support around the `CSR_SEED` interface, with `csr_seed_long()` repeatedly harvesting 16-bit entropy chunks and `arch_get_random_seed_longs()` exposing one machine word of entropy when Zkr exists. Dependencies are `csr.h` and `processor.h`; risks are retry exhaustion, `SEED_OPST_DEAD` fatal state, and the fact that plain `arch_get_random_longs()` is stubbed to return 0.
