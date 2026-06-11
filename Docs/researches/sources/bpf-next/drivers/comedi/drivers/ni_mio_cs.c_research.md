# Research: sources/bpf-next/drivers/comedi/drivers/ni_mio_cs.c

Source group: `group-001207-e51b8cc7ab2d`
Grouped report: `Docs/researches/groups/group-001207-e51b8cc7ab2d_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_mio_cs.c`
- Thin PCMCIA wrapper for DAQCard E-series boards. The real functionality comes from including `ni_mio_common.c`; this file mostly supplies board metadata, PCMCIA resource acquisition, and driver registration.
- Important symbols/config:
  `ni_boards[]` defines per-card capabilities used by the shared core: channel counts, FIFO depths, gain tables, AO properties, speed limits, and CALDAC types.
  `ni_getboardtype()` matches `link->card_id` to a board entry.
  `mio_pcmcia_config_loop()` probes 16-bit I/O windows in `0x20` steps from `0x000` to `0x3e0`.
- Integration role:
  `mio_cs_auto_attach()` identifies the board, enables PCMCIA resources, requests IRQ, allocates `ni_private`, and then calls `ni_E_init(dev, 0, 1)`.
  `mio_cs_detach()` delegates shared cleanup to `mio_common_detach()` and disables the PCMCIA function.
- Dependencies visible here: `comedi_pcmcia`, `comedi_8255`, `ni_stc.h`, and the shared common core via textual inclusion.
- Risks/study notes:
  this path is non-DMA/non-MMIO, so common code follows the port-I/O branches;
  some board comments explicitly say specs are inaccurate;
  the attach path assumes successful manual I/O window probing rather than firmware-style discovery.
