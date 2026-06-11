# Research: sources/bpf-next/drivers/pcmcia/cistpl.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/cistpl.c`
Purpose: low-level CIS memory access, CIS caching/replacement, tuple walking, and tuple parsing for 16-bit PCMCIA cards. Important symbols: `pcmcia_read_cis_mem()`/`pcmcia_write_cis_mem()` perform mapped attribute/common or indirect register access; cache helpers `read_cis_cache()`, `destroy_cis_cache()`, `verify_cis_cache()`, `pcmcia_replace_cis()`; tuple navigation `pccard_get_first_tuple()`/`pccard_get_next_tuple()`/`pccard_get_tuple_data()`; many `parse_*()` functions feed `pcmcia_parse_tuple()`. Dependencies: `struct pcmcia_socket` map state and ops, CIS register constants, resource allocator `pcmcia_find_mem_region()`, sysfs binary attr `pccard_cis_attr`, and security lockdown for CIS replacement. Integration role: this is the parser/transport layer that higher-level driver-services (`pcmcia_cis.c`, `ds.c`) rely on for device identification and config-table decoding. Risks/study notes: parsing is defensive but complex; tuple chains can follow long links, indirect links, and MFC links; fake CIS and cache invalidation materially affect later device matching and requery behavior.
