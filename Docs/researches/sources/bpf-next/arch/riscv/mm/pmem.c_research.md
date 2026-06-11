# Research: sources/bpf-next/arch/riscv/mm/pmem.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/mm/pmem.c`
- Purpose: architecture-specific persistent-memory cache maintenance for RISC-V.
- Important symbols: `arch_wb_cache_pmem()` and `arch_invalidate_pmem()` prefer `noncoherent_cache_ops.{wback,inv}` when `CONFIG_RISCV_NONSTANDARD_CACHE_OPS` is enabled, else fall back to `ALT_CMO_OP(CLEAN/INVAL, ...)` with `riscv_cbom_block_size`.
- Dependencies: uses `virt_to_phys()`, `asm/cacheflush.h`, `asm/dma-noncoherent.h`, and `libnvdimm` interfaces; both functions are GPL-exported.
- Integration/risk/study notes: behavior depends on runtime cache-op availability and alternative patching; correctness is tightly coupled to non-coherent DMA/cache semantics and PMEM durability expectations.
