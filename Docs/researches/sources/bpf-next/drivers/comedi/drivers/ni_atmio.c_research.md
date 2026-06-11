# Research: sources/bpf-next/drivers/comedi/drivers/ni_atmio.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_atmio.c`
Purpose: ISA/ISA-PnP front-end for NI AT-MIO E-series boards, with most device logic delegated to the shared `ni_mio_common.c` implementation. This file mainly defines board descriptors, probe paths, ISA-PnP discovery, and driver attach/detach glue.

Important symbols/configuration: `ni_boards[]` is the critical table: device IDs, PnP IDs, channel counts, FIFO depths, speed limits, AO ranges, and calibration DAC types are all declared there. `ni_irqpin[]` maps ISA IRQ numbers to board-specific interrupt-pin encodings. `ni_atmio_probe()` identifies hardware via `ni_read_eeprom(dev, 511)` and matches against `device_id`.

Dependencies/integration: Depends on `ni_stc.h`, `comedi_8255.h`, ISA PnP APIs, and especially the included `ni_mio_common.c`, which is not shown here and contains the real MIO logic. `ni_atmio_attach()` either uses explicit I/O/IRQ configuration or discovers a PnP device, then calls `ni_E_init()`.

Risks/study notes: Several `isapnp_id` fields are `0x0000`, matching the file comments that many IDs were unknown; auto-discovery coverage is incomplete by design. Because `ni_mio_common.c` is not visible here, behavior beyond attach/probe tables should not be inferred from this file alone. IRQ validation is strict through `ni_irqpin[]`; unsupported but electrically possible IRQs are rejected.
