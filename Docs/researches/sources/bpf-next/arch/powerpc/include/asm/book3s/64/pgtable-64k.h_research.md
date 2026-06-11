# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable-64k.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable-64k.h`
Purpose: Small 64K-page-specific helper overlay.

Important symbols/configuration: `remap_4k_pfn()` delegates to `hash__remap_4k_pfn()` and `BUG()`s if radix is enabled.

Dependencies: Hash-only mixed-page support.

Integration role: Exposes 4K remap on 64K base-page kernels where only hash mode supports it.

Risks: The unconditional `BUG()` under radix makes mode assumptions explicit; callers must gate appropriately.

Study notes: Tiny but clarifies a key capability asymmetry.
