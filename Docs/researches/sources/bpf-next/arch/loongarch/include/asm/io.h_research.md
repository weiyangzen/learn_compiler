# Research: sources/bpf-next/arch/loongarch/include/asm/io.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/io.h`
Architecture MMIO mapping and I/O helpers. `ioremap_prot()` maps physical addresses directly into cached/uncached/writecombine segments based on `_CACHE_MASK`, `ioremap_wc/cache` are convenience wrappers, KFENCE overrides `virt_to_phys`/`phys_to_virt`, and validity-range hooks are declared. Integration is bus/device access; the key study point is that remaps are often segment aliases, so `iounmap()` is a no-op.
