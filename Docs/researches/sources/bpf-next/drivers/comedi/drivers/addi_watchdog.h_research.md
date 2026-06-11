# Research: sources/bpf-next/drivers/comedi/drivers/addi_watchdog.h

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_watchdog.h`
- Purpose: minimal public header for the shared ADDI watchdog helper.
- Important symbols: forward declaration of `struct comedi_subdevice`, prototypes for `addi_watchdog_reset()` and `addi_watchdog_init()`.
- Integration role: included by board drivers that attach watchdog subdevices.
- Study note: all behavior lives in `addi_watchdog.c`; this header is only an interface boundary.
