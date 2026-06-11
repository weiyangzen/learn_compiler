# Research: sources/bpf-next/arch/s390/include/asm/io.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/io.h`
s390 I/O mapping facade: exports `xlate_dev_mem_ptr()`/`unxlate_dev_mem_ptr()`, defines `_PAGE_IOREMAP`, and makes `ioport_map()` a stub returning `NULL` because traditional port I/O is not used. Under `CONFIG_PCI`, raw MMIO and memcpy/set helpers are redirected to zPCI implementations, and `pci_iomap*` are arch-private because BAR space is not disjoint on s390. Integration is with generic `asm-generic/io.h` and zPCI MMIO cookies; risk is assuming x86-like I/O port semantics or generic `pci_iomap` behavior.
