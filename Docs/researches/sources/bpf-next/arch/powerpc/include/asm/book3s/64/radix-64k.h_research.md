# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-64k.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-64k.h`
Purpose: Radix MMU page-table geometry for 64K-page kernels.

Important symbols/configuration: `RADIX_*_INDEX_SIZE` with 256-byte PTE fragments; fragment count macros.

Dependencies: None beyond page-size constants.

Integration role: Counterpart to `radix-4k.h`, specializing radix table sizes for 64K base pages.

Risks: Same as above; wrong geometry breaks walk logic.

Study notes: Compare with 4K variant to see how radix keeps same upper levels but changes PTE fanout.
