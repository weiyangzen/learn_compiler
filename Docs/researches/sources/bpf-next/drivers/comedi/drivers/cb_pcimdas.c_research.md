# Research: sources/bpf-next/drivers/comedi/drivers/cb_pcimdas.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/cb_pcimdas.c`
- Purpose: Comedi driver for PCIM-DAS1602/16 and PCIe-DAS1602/16, limited to simple AI, AO, DIO, and an exposed 8254 counter/pacer subdevice.
- Important symbols/configuration: BAR2/BAR3/BAR4 register maps encode AI trigger, mux, pacer, burst, gain, and main-connector DIO. `cb_pcimdas_pacer_clk()`, `cb_pcimdas_is_ai_se()`, and `cb_pcimdas_is_ai_uni()` derive runtime configuration from board status bits and jumpers/switches.
- Dependencies: Comedi PCI core, `comedi_8255`, `comedi_8254`, and PLX9052 definitions. Uses I/O-mapped 8254 allocation via `comedi_8254_io_alloc()`.
- Integration role: `auto_attach()` enables PCI, binds hardware-dependent AI range/channel layout, exposes AO with readback, adds one 8255 DIO subdevice plus separate 4-bit DI/DO on the main connector, and wraps the on-board 8254 as a counter subdevice while marking counters 1 and 2 busy for pacer use.
- Risks: driver comments explicitly call it experimental and lacking interrupts, multichannel AI, and FIFO AI despite apparent hardware support. AI read path assumes single-channel polled conversions and reprograms mux/range each call. AO range is jumper-set and not software-readable, so the range table is descriptive rather than enforced.
- Study notes: read `cb_pcimdas_ai_insn_read()` for the current supported acquisition model and `cb_pcimdas_counter_insn_config()` for how board-specific clock-source control is layered on top of generic 8254 support.
