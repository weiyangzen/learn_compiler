# Research: sources/bpf-next/drivers/comedi/drivers/usbdux.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/drivers/usbdux.c`
Comedi USB driver for USB-DUX devices, covering analog input/output, DIO, counters, and PWM with firmware loading and isochronous/bulk USB traffic management. Key symbols are `struct usbdux_private`, command IDs like `USBDUX_CMD_MULT_AI`/`_AO`/`_DIO_BITS`, URB handlers such as `usbduxsub_ai_isoc_irq()` and `usbduxsub_ao_isoc_irq()`, and command validators `usbdux_ai_cmdtest()`/`usbdux_ao_cmdtest()`; it depends heavily on Comedi core helpers, USB core, firmware loading, and range tables. Integration-wise `usbdux_auto_attach()` allocates buffers, selects altsetting 3, loads FX2 firmware, and exposes 4 or 5 Comedi subdevices depending on USB speed. Risks/study notes: teardown paths rely on serialized `mut` locking but some partial-allocation failures can leak intermediate buffers/URBs, async handlers deliberately avoid `comedi_handle_events()` because cancel would unlink URBs, and device timing behavior is encoded in USB-frame assumptions that directly shape accepted command arguments.
