# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_client.h

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_client.h`
- Purpose: consumer-side API for KCS BMC devices.
- Important symbols: `struct kcs_bmc_driver_ops` (`add_device`, `remove_device`), `struct kcs_bmc_driver`, `struct kcs_bmc_client_ops` (`event`), and `struct kcs_bmc_client`.
- Integration role: lets higher-level consumers register for all KCS devices and lets a single runtime client bind to one device for interrupt-driven I/O.
- Study notes: also exposes the core access/manipulation helpers and event-mask API used by consumers.
