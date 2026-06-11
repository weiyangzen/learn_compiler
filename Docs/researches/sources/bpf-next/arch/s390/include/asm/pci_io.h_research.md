# Research: sources/bpf-next/arch/s390/include/asm/pci_io.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci_io.h`
Implements typed zPCI MMIO accessors and generic memcpy/set-over-MMIO helpers. It defines the iomap address encoding scheme (`ZPCI_IOMAP_*`), request packing, single-value `zpci_read_*`/`zpci_write_*`, block-vs-single write selection, boundary-aware chunk sizing (`zpci_get_max_io_size()`), and buffered `zpci_memset_io()`. Integration is with `pci_insn.h` low-level load/store and `io.h` redirections; key risks are 4K boundary rules, maximum transfer sizes, and dynamically allocating temporary memory for memset.
