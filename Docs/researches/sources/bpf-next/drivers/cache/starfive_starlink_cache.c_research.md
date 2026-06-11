# Research: sources/bpf-next/drivers/cache/starfive_starlink_cache.c

Source group: `group-001080-7cb98b2a28fe`
Grouped report: `Docs/researches/groups/group-001080-7cb98b2a28fe_research.md`

## `sources/bpf-next/drivers/cache/starfive_starlink_cache.c`
Purpose: early-init noncoherent DMA cache-maintenance support for StarFive StarLink cache controller.

Important symbols/configuration: global `starlink_cache_base`; register interface uses start/end address registers plus `STARLINK_CACHE_FLUSH_CTL`; supported operation modes are clean+invalidate, invalidate-only, and clean-shared; compatible is `starfive,jh8100-starlink-cache`; DT property `cache-block-size` must be aligned to `0x40`.

Dependencies: RISC-V noncoherent cache-op framework, OF MMIO mapping, 64-bit MMIO helpers, and atomic polling via `readq_poll_timeout_atomic()`.

Integration role: `starlink_cache_init()` reads DT block size, maps the controller, publishes `riscv_cbom_block_size`, marks noncoherent support, and registers range-based DMA cache ops. Each op writes `[paddr, paddr + size]` into hardware and polls for completion.

Risks: no explicit zero-length fast path; end-address semantics are delegated entirely to hardware and the code does not align the range itself; timeout is long (`5s`) and only emits a warning, not an error return. The implementation is singleton and early-init only.

Study notes: unlike `ax45mp_cache.c`, this driver does not walk cache lines in software; it delegates whole-range maintenance to hardware. The only validation at init is block-size alignment.
