# Research: sources/bpf-next/arch/parisc/include/asm/io.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/io.h`
Core PA I/O API: physical-address GSC MMIO accessors, ioremap policy, PCI/EISA/BUG-backed port I/O selection, 64-bit MMIO declarations, repeated I/O helpers, and bus-address conversion helpers. It is central to every device driver; major risks are ordering/posting semantics, some accessors temporarily masking PSW bits, and runtime `BUG()` on unsupported legacy I/O paths.
