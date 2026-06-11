# Research: sources/bpf-next/drivers/pcmcia/socket_sysfs.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/socket_sysfs.c`
Implements generic socket sysfs attributes for card type/voltage, manual insert/eject, suspend/resume, IRQ-mask adjustment, and resource-setup completion. Important symbols are the attribute handlers, `pccard_socket_attributes`, and the exported `pccard_sysfs_add_socket()` / `_remove_socket()`. It depends on the PCMCIA core (`pcmcia_parse_uevents`, socket state fields, `ops_mutex`) rather than on hardware drivers directly. Risks/study notes: `card_irq_mask` store does `s->irq_mask &= mask` rather than assignment, so users can only clear bits; write handlers accept very loose string parsing and mostly translate directly to uevents.
