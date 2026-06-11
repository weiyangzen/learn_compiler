# Research: sources/bpf-next/arch/riscv/mm/cache-ops.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/cache-ops.c`
- Purpose and integration: registration point for non-standard noncoherent cache-maintenance callbacks.
- Key symbols/config/deps/risks: `noncoherent_cache_ops` is a global `__ro_after_init` struct filled by `riscv_noncoherent_register_cache_ops()`. It is tiny but critical glue for SoC-specific cache ops used later in DMA sync paths.
