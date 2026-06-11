# Research: sources/bpf-next/drivers/pnp/Kconfig

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/Kconfig`
Purpose: top-level Plug and Play menu and protocol fan-out. Important config: `PNP` depends on `HAS_IOMEM` plus `ISA || ACPI`; `PNP_DEBUG_MESSAGES` controls whether debug logging code exists at all; subprotocol Kconfigs for ISA PnP, PNPBIOS, and PNPACPI are sourced only when `PNP` is enabled. Integration role: root switch for the entire PnP subsystem.
