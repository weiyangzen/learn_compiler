# Research: sources/bpf-next/drivers/comedi/drivers/addi_apci_1564.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_apci_1564.c`
- Purpose: feature-rich APCI-1564 driver covering 32 DI, 32 DO, COS interrupts, watchdog, 12-bit timer, 3 counters, and 2 diagnostic inputs, with support for two PLD I/O-map revisions.
- Key symbols: revision-sensitive BAR layout macros, `struct apci1564_private`, `apci1564_reset()`, IRQ handler `apci1564_interrupt()`, COS config/cmd/cancel, timer and counter `insn_*` handlers.
- Dependencies: COMEDI PCI, shared ADDI timer/counter/watchdog register definitions (`addi_tcw.h`, `addi_watchdog.h`), IRQ/event APIs.
- Integration role: `auto_attach` reads EEPROM revision bits to choose address map, requests IRQ, then exposes 7 subdevices: DI, DO, COS/IRQ, timer, counters, watchdog, diagnostics.
- Risks:
  - Timer and counter interfaces contain explicit FIXME notes: timebase semantics and counter modes are only partially understood and raw values may leak through.
  - COS masks are post-clamped to channels `[19:4]`; mis-shifted userspace masks get truncated rather than rejected.
  - Shared `dev->read_subdev` carries event word plus input snapshot; consumers need board-specific bit decoding.
