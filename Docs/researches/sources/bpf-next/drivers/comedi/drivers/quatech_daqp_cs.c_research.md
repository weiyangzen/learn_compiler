# Research: sources/bpf-next/drivers/comedi/drivers/quatech_daqp_cs.c

Source group: `group-001212-3973bc61602b`
Grouped report: `Docs/researches/groups/group-001212-3973bc61602b_research.md`

## `sources/bpf-next/drivers/comedi/drivers/quatech_daqp_cs.c`
Purpose: PCMCIA Comedi driver for Quatech DAQP-208/308 data acquisition cards, covering AI, AO, DI, and DO, with optional interrupt-driven AI command mode.

Important symbols/configuration: The register block is densely defined at the top. `daqp_private` stores pacer divider and suspend/resume stop flag. `daqp_ai_insn_read()` handles one-shot ADC reads; `daqp_ai_cmdtest()`/`daqp_ai_cmd()` implement timed streaming with a programmed scanlist and FIFO threshold strategy; `daqp_interrupt()` drains the FIFO into Comedi buffers; `daqp_ao_insn_write()` performs direct-update DAC writes.

Dependencies: Comedi PCMCIA helpers (`comedi_pcmcia_enable`, `comedi_pcmcia_auto_config`), PCMCIA IRQ lifecycle, core Comedi timing/trigger helpers, and port I/O.

Integration role: Maps the DAQP card into four subdevices and uses the card FIFO plus IRQs to support buffered AI acquisition when an IRQ is assigned. Suspend/resume gates all I/O through `devpriv->stop`.

Risks: Triggering capabilities are intentionally incomplete; comments list unsupported external/timed DAC modes and other omissions. FIFO threshold behavior is deliberately approximate and may overshoot requested samples by a small amount. `daqp_clear_events()` depends on repeated status reads to clear sticky bits, which suggests hardware fragility. AO timing is slow enough that userspace write bursts may block on `comedi_timeout()`.

Study notes: The scanlist programming format and FIFO-threshold algorithm are the core ideas. This is also a good example of a Comedi PCMCIA driver using both instruction mode and async command mode.
