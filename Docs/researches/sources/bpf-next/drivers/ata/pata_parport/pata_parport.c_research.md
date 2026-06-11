# Research: sources/bpf-next/drivers/ata/pata_parport/pata_parport.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/pata_parport.c`
Shared subsystem core that bridges many `pi_protocol` backends to libata and the Linux parport bus. Important symbols are `struct pi_adapter` ownership flow, permanent claim/release helpers `pi_connect()`/`pi_disconnect()`, libata SFF callbacks remapped through `pi->proto`, probe logic (`pi_probe_unit()`, `pi_probe_mode()`), sysfs device management via `new_device`/`delete_device`, and parport attach/detach hooks. Dependencies span libata, parport, the custom `pata_parport_bus_type`, IDR/IDA, module refs, and per-protocol callbacks from `pata_parport.h`; integration role is the central runtime bus manager for all parallel-port ATA protocols. Main risks/study notes: the driver intentionally keeps the parport claimed for the device lifetime, blocking chained devices and printer sharing; sysfs parsing is ad hoc; and `new_device_store()` takes a driver reference with `driver_find()` but never visibly drops it.
