# Research: sources/bpf-next/arch/riscv/kernel/pi/archrandom_early.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/pi/archrandom_early.c`
- Purpose: early KASLR seed retrieval from the `zkr` entropy CSR path, before normal feature infrastructure is available.
- Important symbols: `get_kaslr_seed_zkr()`.
- Dependencies: early DT ISA-extension matching, `csr_seed_long()`, locally redefined macros to neuter unavailable infrastructure from `asm/archrandom.h`.
- Integration role: supplements DT `kaslr-seed` with hardware entropy if every CPU advertises `zkr`.
- Risks: intentionally lies to included helpers about feature plumbing; only the direct CSR path is usable here.
- Study notes: returns zero unless all enabled CPU nodes report `zkr` and the CSR read succeeds.
