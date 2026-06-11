# Research: sources/bpf-next/drivers/comedi/drivers/ni_daq_700.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_daq_700.c`
Purpose: PCMCIA Comedi driver for the DAQCard-700, exposing fixed-direction 16-bit DIO and simple instruction-based analog input. The code is small and highly board-specific.

Important symbols/configuration: `DIO_W/DIO_R`, `CMD_R*`, `STA_R*`, `ADFIFO_R`, and `CMO_R` define the card interface. `daq700_dio_insn_config()` hard-fixes `s->io_bits = 0x00ff`, reflecting 8 output bits and 8 input bits. `daq700_ai_rinsn()` selects single-ended vs differential mode from `AREF_DIFF`, maps Comedi range indices to hardware, manually triggers each conversion, waits with `daq700_ai_eoc()`, and converts from bipolar offset binary with `^ 0x0800`.

Dependencies/integration: Uses `comedi_pcmcia_enable()`, PCMCIA IDs, and standard Comedi instruction APIs. There is no async command path; IRQ is explicitly “assigned but not used” in the header and unused in code.

Risks/study notes: AI conversion logic depends on specific counter-mode writes to `CMO_R`; this is delicate and hardware-timed (`udelay(2)` after mux writes). DIO state returns the software output latch for low byte and live input port for high byte, so readback is asymmetric by design. The comment says AI may be 16 single-ended or 8 differential, but `s->n_chan` is fixed at 16 and mode is encoded via `AREF_DIFF`.
