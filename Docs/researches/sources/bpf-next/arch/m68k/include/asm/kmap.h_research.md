# Research: sources/bpf-next/arch/m68k/include/asm/kmap.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/kmap.h`
Purpose: declares MMU-side ioremap/iounmap and simple `memset_io`/`memcpy_*io` helpers, plus trivial `ioport_map()` for all builds. Important symbols are `__ioremap()`, `ioremap()`, `ioremap_wt()`, `iounmap()`, and the builtins-based memory helpers. Integration role is the bridge between physical device addresses and `__iomem` pointers. Risks/study notes: on m68k `ioport_map()` is just a cast, so port-vs-memory separation is largely conventional.
