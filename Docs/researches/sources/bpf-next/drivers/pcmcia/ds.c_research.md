# Research: sources/bpf-next/drivers/pcmcia/ds.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/ds.c`
Purpose: 16-bit PCMCIA driver-services bus layer handling driver registration, device enumeration, matching, sysfs per-device attributes, runtime PM, CIS-based identification, and requery/load-firmware workflows. Important symbols: `pcmcia_register_driver()`/`pcmcia_unregister_driver()`, `pcmcia_bus_type`, dynamic ID support via `new_id_store()`, device lifecycle `pcmcia_device_add()`, `pcmcia_card_add()/remove()`, matching logic `pcmcia_devmatch()`/`pcmcia_bus_match()`, and firmware-based fake CIS loading under `CONFIG_PCMCIA_LOAD_CIS`. Dependencies: `cs_internal.h` callbacks, CIS parsing helpers, CRC32 for product-string hashes, firmware loader, bus/class infrastructure, resource/IRQ helpers. Integration role: creates one or more `struct pcmcia_device` instances per inserted card function and binds them to PCMCIA client drivers using CIS-derived identity. Risks/study notes: pseudo-multifunction-card logic (`pcmcia_pfc`, `device_no`) is subtle; FUNC_ID matching is intentionally gated by userspace acknowledgment; fake CIS replacement can force re-enumeration when function count changes.
