# Research: sources/bpf-next/drivers/comedi/drivers/c6xdigio.c

Source group: `group-001202-571f40aaadfc`
Grouped report: `Docs/researches/groups/group-001202-571f40aaadfc_research.md`

## `sources/bpf-next/drivers/comedi/drivers/c6xdigio.c`
- Purpose: Legacy Comedi driver for the Mechatronic Systems `C6x_DIGIO` DSP daughter card. It provides two PWM outputs and two encoder/counter inputs via a small custom I/O protocol.
- Important symbols/config: three-register interface (`DATA`, `STATUS`, `CTRL`), status polling in `c6xdigio_chk_status()`, serialized PWM writes in `c6xdigio_pwm_write()`, serialized encoder reads in `c6xdigio_encoder_read()`, and manual initialization in `c6xdigio_init()`. Attach is legacy/manual through `it->options[0]` rather than PCI auto-discovery.
- Integration role: `c6xdigio_attach()` reserves a 3-byte I/O region, allocates two subdevices (`COMEDI_SUBD_PWM` and `COMEDI_SUBD_COUNTER`), and optionally registers a PnP helper driver at module init just to activate parallel-port style resources.
- Dependencies: legacy `comedidev.h` API, raw port I/O, optional PnP registration, and no interrupt use. Readback for PWM is stored by packing both channel values into `s->state`.
- Risks/study notes: low-level command helpers return errors, but callers such as `c6xdigio_pwm_write()`, `c6xdigio_encoder_read()`, and `c6xdigio_init()` ignore them, so bus/protocol failures are mostly silent. `C6XDIGIO_TIME_OUT` is a tight polling loop with no delay, which may be fragile on slower hardware. There is also a visible state-pack bug in `c6xdigio_pwm_insn_write()`: `s->state &= (0xffff << (16 * chan))` preserves the selected halfword and clears the other channel, instead of clearing only the selected channel’s bits.
