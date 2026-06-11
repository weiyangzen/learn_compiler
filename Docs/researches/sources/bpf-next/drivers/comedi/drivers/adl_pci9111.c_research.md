# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci9111.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci9111.c`
- PCI Comedi driver for ADLink PCI-9111HR with 4 subdevices: 16-ch AI, 1-ch AO, 16-bit DI, 16-bit DO. Core symbols are the PCI9111 register/bit macros, `pci9111_private_data` (`lcr_io_base`, `scan_delay`, chunk bookkeeping, bounce buffer), PLX9052 interrupt programming via `plx9050_interrupt_control()`, and AI command validation in `pci9111_ai_do_cmd_test()`.
- Integration is classic Comedi PCI auto-attach: BAR1 is PLX local config, BAR2 is device I/O, optional IRQ enables async AI with 8254 pacer support. Visible risks: driver is marked experimental, chanlist is tightly constrained (consecutive from channel 0, same range/aref), only one timer forces scan timing quantization, and FIFO-half-full handling has nontrivial sample discard logic when `scan_begin_src == TRIG_TIMER`.
