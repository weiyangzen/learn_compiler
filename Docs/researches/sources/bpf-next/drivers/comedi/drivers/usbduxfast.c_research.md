# Research: sources/bpf-next/drivers/comedi/drivers/usbduxfast.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/comedi/drivers/usbduxfast.c`
USB-DUX-FAST Comedi driver focused on high-speed analog input streaming plus single-shot reads, using firmware-programmed GPIF state machines and bulk transfers. Important pieces are `struct usbduxfast_private`, `usbduxfast_cmd_data()` for programming the waveform/GPIF descriptor in `duxbuf`, `usbduxfast_ai_cmdtest()`/`usbduxfast_ai_cmd()`, and the PACKETS_TO_IGNORE logic that discards stale pipeline data; it depends on Comedi USB glue, FX2 firmware upload, and USB bulk URBs. Integration role: `usbduxfast_auto_attach()` requires USB 2.0 high-speed, switches to alternate setting 1, loads firmware, and exposes a single AI subdevice. Risks/study notes: channel-list validation is strict and hardware-specific (consecutive channels, restricted lengths, uniform gains for larger scans), the GPIF programming logic is dense and timing-sensitive, and attach-time allocation failure handling is sparse like `usbdux.c`.
