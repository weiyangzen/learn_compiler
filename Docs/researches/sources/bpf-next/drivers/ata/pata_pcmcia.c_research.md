# Research: sources/bpf-next/drivers/ata/pata_pcmcia.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_pcmcia.c`
PCMCIA libata driver for ATA/ATAPI cards, mostly PIO-only, with special handling for ghost slave devices and an 8-bit path for TI-emulated hardware. Key pieces are `pcmcia_set_mode()`’s ghost-device heuristic based on IDENTIFY strings, `pcmcia_check_one_config()` resource shaping, alternate 8-bit data path helpers, and `pcmcia_init_one()`’s mapping of PCMCIA resources into one or two libata ports. It depends on the PCMCIA CIS/config APIs, libata SFF helpers, and a large `pcmcia_device_id` table. Risks/study notes: the ghost detection heuristic can suppress a real slave if firmware strings are duplicated, timing is forced to very conservative PIO0 behavior, and some cards use synthesized ctl-space layouts (`io + 0x0e`).
