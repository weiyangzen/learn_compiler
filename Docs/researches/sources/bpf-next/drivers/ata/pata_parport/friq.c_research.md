# Research: sources/bpf-next/drivers/ata/pata_parport/friq.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/friq.c`
Freecom IQ ASIC-2 protocol driver with device-power management behavior layered into protocol bringup/teardown. Important symbols are the `CMD()` macro encoding the device command preamble, `friq_test_proto()` which powers the device on, `friq_log_adapter()` which disables the sleep timer, and `friq_release_proto()` which powers the device back down. It depends on the parport core and registers via `module_pata_parport_driver(friq)`. Risks/study notes: module lifetime affects hardware power state, as documented in the header comment; the protocol mixes enumeration and power policy, so failures can have side effects beyond plain I/O detection.
