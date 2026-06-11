# Research: sources/bpf-next/drivers/comedi/drivers/ni_pcidio.c

Source group: `group-001207-e51b8cc7ab2d`
Grouped report: `Docs/researches/groups/group-001207-e51b8cc7ab2d_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_pcidio.c`
- Separate Comedi PCI driver for NI digital-only high-speed boards (`PCI-DIO-32HS`, `PXI/PCI-6533`, `PCI-6534`). It exposes one 32-bit DIO subdevice and supports async timed input, primarily through DMA.
- Important symbols/config:
  the large register block at top documents the device programming model;
  `USE_DMA` selects DMA-centric behavior and changes interrupt enables via `INT_EN`;
  `nidio_board` captures board traits, including `uses_firmware` for `PCI-6534`;
  `nidio96_private` stores MITE state and cached mode bits.
- Data path:
  `ni_pcidio_insn_config()` / `ni_pcidio_insn_bits()` handle simple per-line direction and I/O.
  `ni_pcidio_cmdtest()` validates only `TRIG_NOW|TRIG_INT` start, `TRIG_TIMER|TRIG_EXT` scan clock, `TRIG_COUNT|TRIG_NONE` stop.
  `ni_pcidio_cmd()` programs protocol registers for either internal-REQ timed input or external-REQ input, then arms DMA/interrupts.
  `nidio_interrupt()` acknowledges MITE link completion, drains FIFO if needed, and reports EOA/error events.
- DMA/firmware integration:
  `setup_mite_dma()` allocates a MITE channel constrained to channels 1..2, arms it, and ties it to the Comedi buffer.
  `pci_6534_upload_firmware()` loads three firmware images in sequence using `comedi_load_firmware()`, with explicit FPGA reset/load handshakes.
- Dependencies visible here: `comedi_pci`, MITE DMA API, PCI firmware loading helpers, and Linux IRQ/scheduling APIs.
- Risks/study notes:
  comments admit support is limited to simple DIO and timed input; handshaking modes are not implemented;
  interrupt code has hard work caps and may shut interrupts off on overload;
  there is an explicit `XXX need to byteswap sync'ed dma`;
  firmware binaries are external runtime dependencies for `PCI-6534`.
