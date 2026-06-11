# Research: sources/bpf-next/drivers/soundwire/bus_type.c

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/bus_type.c`
Purpose: registers the Linux `soundwire` bus type and handles slave-driver matching, probing, removal, shutdown, modalias generation, and late status sync at probe time. Important symbols: `sdw_bus_type`, `sdw_bus_match()`, `sdw_bus_probe()`, `sdw_slave_modalias()`, `sdw_slave_uevent()`, `__sdw_register_driver()`, `sdw_unregister_driver()`. Dependencies: SoundWire slave/device/driver abstractions, PM domains, IDA allocation, sysfs attribute groups, and optional ACPI/OF firmware nodes.

Integration role: binds enumerated `sdw_slave` devices from `bus.c` to codec/peripheral drivers, attaches power domains, and initializes dynamic DPN sysfs plus IRQ mapping if requested. Risks: probe requires a firmware node, so runtime-discovered devices without firmware description only remain visible/unbound; power-domain attach happens before driver probe and must unwind through probe failure paths. Study notes: modalias format is `sdw:mMMMMpPPPPvVVcCC`, and `update_status` may be invoked immediately after probe to synchronize software with already-active hardware.
