# Research: sources/bpf-next/arch/arm/include/asm/io.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/io.h`
Purpose: ARM MMIO, port I/O emulation, and ioremap interface. Important pieces include raw accessors `__raw_read*/write*`, endian-aware `readl/writel` and `inb/outb` families, ioremap variants and memory types, MMIO memcpy/set helpers, PCI config/IOSPACE helpers, and optional barrier insertion via `__iormb/__iowmb`. Depends on byteorder, page/io mapping, machine IO translation, and generic IO infrastructure; this is the central arch IO contract for drivers. Risks/study: ordering semantics differ between relaxed and non-relaxed accessors, halfword raw accesses vary pre-v6, and the distinction between device vs normal-memory ioremap types is important for correctness.
