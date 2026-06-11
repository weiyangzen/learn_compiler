# Research: sources/bpf-next/arch/riscv/mm/cacheflush.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/cacheflush.c`
- Purpose and integration: instruction-cache flush policy, CBO block-size discovery, and userspace icache-flush context controls. It handles both SMP shootdowns and deferred per-mm stale-mask flushing.
- Key symbols/config/deps/risks: `flush_icache_mm()` uses `mm->context.icache_stale_mask`, SBI remote fence or IPIs, and per-thread/per-process policy flags via `riscv_set_icache_flush_ctx()`. Study the memory-ordering comments and the DT/ACPI block-size discovery; both are architecture contract points.
