# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_3120.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_3120.c`
- Purpose: complex analog-input-focused driver for APCI-3120/APCI-3001 with DMA-capable async AI, optional AO, small DI/DO, and a timer/counter/watchdog-like timer 2 block.
- Key symbols:
  - Hardware/DMA: `struct apci3120_private`, `struct apci3120_dmabuf`, `apci3120_addon_write()`, `apci3120_init_dma()`, `apci3120_setup_dma()`, `apci3120_interrupt_dma()`.
  - Timing/control: `apci3120_ns_to_timer()`, timer read/write/mode helpers, `apci3120_set_chanlist()`.
  - AI/AO ops: `apci3120_ai_cmdtest()`, `apci3120_ai_cmd()`, `apci3120_ai_insn_read()`, `apci3120_ao_insn_write()`.
- Dependencies: COMEDI PCI core, AMCC S5933 DMA registers, async buffer helpers, DMA-coherent allocations, readback helper for AO.
- Integration role: on IRQ-capable systems, `auto_attach` enables PCI bus mastering, may allocate one or two DMA buffers, and exposes 5 subdevices: AI, optional AO, DI, DO, timer.
- Risks:
  - DMA path has many hardware-specific assumptions: transfer count handling, FIFO advance mode, double-buffer restart policy, and scan-byte alignment.
  - EOS interrupt branch appears to set `devpriv->mode |= APCI3120_MODE_EOS_IRQ_ENA` after servicing, which looks like reasserting rather than clearing; worth checking against hardware docs.
  - Timer 2 is multiplexed across timer/counter/watchdog modes and shares board control fields with DIO bits.
