# Research: sources/bpf-next/drivers/comedi/drivers/ni_atmio16d.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_atmio16d.c`
Purpose: Legacy ISA driver for AT-MIO-16/16D boards with AI, AO, onboard DIO, optional 8255 DIO, AM9513 timers, and experimental interrupt-driven acquisition. The code directly programs counters and mux tables rather than using a shared abstraction.

Important symbols/configuration: `COM_REG_*`, `STAT_REG`, `MUX_*`, `AM9513A_*`, and DAC register macros define the hardware ABI. `struct atmio16d_private` stores jumper/config-derived ADC/AO coding and range choices along with command-register shadow state. `atmio16d_ai_cmd()` builds mux/gain scan tables, programs sample/scan timers in the AM9513A, and enables DAQ plus conversion interrupts; `atmio16d_ai_insn_read()` is the simpler single-conversion path.

Dependencies/integration: Uses legacy Comedi ISA APIs and optional `subdev_8255_io_init()` for the `atmio16d` variant. Attach exposes AI, AO, DIO, and optionally a fourth 8255 subdevice.

Risks/study notes: The file header calls status “unknown” and the async path labels itself “uber-experimental”; command mode should be treated as fragile. Interrupt handling writes raw FIFO values without explicit overflow/stop accounting beyond what command setup implies. AO reference selection options are stored in `devpriv` but not visibly programmed into hardware in this file.
