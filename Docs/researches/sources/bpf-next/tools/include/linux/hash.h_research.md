# Research: sources/bpf-next/tools/include/linux/hash.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/hash.h`
Purpose: generic integer/pointer hashing helpers. Important symbols: `GOLDEN_RATIO_{32,64}`, `hash_32`, `hash_64`, `hash_long`, `hash_ptr`, and `hash32_ptr`, with optional arch overrides via `<asm/hash.h>`. Dependencies/integration: uses `BITS_PER_LONG`, `asm/types.h`, and `linux/compiler.h`; higher-level tables use these as bucket selectors. Risk/study note: `hash32_ptr` is explicitly a fold, not a strong hash, and cross-arch behavior differs by word size.
