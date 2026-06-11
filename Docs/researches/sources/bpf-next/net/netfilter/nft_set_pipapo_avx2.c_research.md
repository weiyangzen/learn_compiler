# Research: sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_pipapo_avx2.c`
- Purpose: x86-64 AVX2-accelerated lookup engine for PIPAPO, with specialized kernels for common field widths and a fallback to the generic bitmap logic for uncommon widths.
- Important symbols: AVX2 load/and/store macros, `nft_pipapo_avx2_refill()`, `nft_pipapo_avx2_lookup_*()` families, `pipapo_get_avx2()`, `nft_pipapo_avx2_lookup()`, `nft_pipapo_avx2_estimate()`.
- Dependencies/integration: requires `CONFIG_X86_64`, non-UML, AVX2 CPU support, usable kernel FPU context, and the shared PIPAPO field/match layout. It is selected by the AVX2 set type or at runtime by `pipapo_get()`.
- Risks: BH/FPU discipline is critical; the code mixes inline asm, per-CPU scratch state, and manual control-flow shortcuts, so maintenance burden is high; uncommon field sizes fall back to slower generic logic.
- Study notes: the acceleration is not a separate algorithm, just a vectorized implementation of the same bucket-intersection and refill pipeline. The file also optimizes result-map initialization by avoiding the generic all-ones fill for the first field.
