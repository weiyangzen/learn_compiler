# Research: sources/bpf-next/lib/iomap.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/iomap.c`
- Purpose: generic `ioread*`/`iowrite*`, repeated port/MMIO transfers, and lightweight PIO cookie mapping for arches that do not override this logic.
- Important symbols/config: `PIO_OFFSET/PIO_MASK/PIO_RESERVED` encode PIO addresses into fake low-memory cookies; `IO_COND()` dispatches PIO vs MMIO; `CONFIG_64BIT`, `CONFIG_HAS_IOPORT_MAP`, and `CONFIG_PCI` gate 64-bit accessors, `ioport_map()`, and `pci_iounmap()`.
- Dependencies: low-level `inb/outb`, `readb/writeb`, `__raw_*`, endian helpers (`swab*`), KMSAN hooks (`__no_kmsan_checks`, `kmsan_check_memory`, `kmsan_unpoison_memory`), PCI/sysfs export machinery.
- Integration role: this is the default backend used by drivers and subsystems through exported symbols like `ioread8`, `iowrite32be`, `ioread32_rep`, `ioport_map`, etc.
- Risks: generic cookie scheme assumes MMIO mappings are not in low address space; repeated `__raw_*` helpers explicitly avoid byte-order conversion and barriers; invalid low cookies only warn via `bad_io_access()` and return all-ones fallback values.
- Study notes: 64-bit PIO helpers model device register ordering (`lo_hi` vs `hi_lo`); repeated-copy paths deliberately separate sanitization from transport semantics.
