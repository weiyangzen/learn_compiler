# Research: sources/bpf-next/drivers/ssb/main.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/main.c`
- Purpose: central SSB subsystem core. It owns bus registration, device enumeration/registration, suspend/resume glue, early-boot attach deferral, power management helpers, and exported common utilities like clock calculation and DMA translation.
- Important symbols: `ssb_bus_register`, `ssb_bus_unregister`, `ssb_devices_register`, `ssb_attach_queued_buses`, `__ssb_driver_register`, `ssb_device_enable/disable`, `ssb_bus_powerup/may_powerdown`, `ssb_clockspeed`, `ssb_calc_clock_rate`.
- Configuration/integration: supports PCI, PCMCIA, SDIO, and direct SoC hosts; queues buses during early boot until `fs_initcall(ssb_modinit)` can safely attach them; initializes bridge helpers and optional subdrivers (`b43_pci_bridge`, PCMCIA host, GigE).
- Dependencies: coordinates nearly every other SSB source file. Bus transport init comes from `pci.c`/PCMCIA/SDIO/host_soc code; system-core init uses chipcommon/extif/mipscore; driver binding uses its own `ssb_bustype`.
- Risks: early-boot attach queue and global bus lists are subtle; failures during queued attach can drop later buses. Device registration intentionally skips system cores, so understanding which cores appear as Linux devices requires reading the exclusion switch in `ssb_devices_register`.
- Study notes: this is the architectural anchor file. For study, trace one registration path (`ssb_bus_*_register` -> `ssb_bus_register` -> scan/init/invariants -> queue/attach -> device register) and one core lifecycle path (`ssb_device_enable/disable`).
