# Research: sources/bpf-next/include/asm-generic/io.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/io.h`
- Purpose: the main generic MMIO/PIO access layer, including ordering, tracing, repeated accesses, ioremap/ioport fallbacks, and endian conversion.
- Key symbols/config: barriers `__io_*`, raw accessors `__raw_read/write*`, ordered `read*/write*`, relaxed variants, string accessors, port I/O `in*/out*`, `ioremap*`, `ioport_map`, `virt_to_phys`/`phys_to_virt`, `memcpy_*io`; tracing gated by `CONFIG_TRACE_MMIO_ACCESS`.
- Dependencies/integration: depends on page translation macros, endian helpers, `mmiowb`, PCI iomap helpers, optional `CONFIG_GENERIC_IOMAP`, `CONFIG_HAS_IOPORT`, `CONFIG_MMU`, and many arch override points.
- Risks/study notes: this is one of the most integration-heavy headers in the set; ordering semantics differ across normal/relaxed/PIO/MMIO APIs, and NOMMU `ioremap()` being an identity mapping is only valid on suitable platforms.
