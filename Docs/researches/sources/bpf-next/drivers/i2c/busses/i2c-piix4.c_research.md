# Research: sources/bpf-next/drivers/i2c/busses/i2c-piix4.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-piix4.c`
- Purpose: full SMBus host driver for classic PIIX4-family PCI controllers plus SB800/Hudson/KerNCZ derivatives, including multi-port SB800 handling and optional auxiliary adapters.
- Important symbols/config: `piix4_setup*()` discover/enable SMBus base addresses, reject blacklisted DMI systems, and optionally honor dangerous `force`/`force_addr`; `piix4_transaction()` executes low-level host cycles; `piix4_access()` maps SMBus protocol ops to host registers; SB800 paths add `piix4_sb800_region_request/release()`, `piix4_sb800_port_sel()`, IMC coordination, and multi-adapter registration.
- Dependencies/integration/risks: depends on PCI config space, ACPI region ownership checks, DMI safety tables, and exported helpers shared via namespace `"PIIX4_SMBUS"`; global state (`piix4_main_adapters`, SB800 port selector globals) means this code assumes one physical controller family instance; risky areas are forced enable/address programming, subtle region ownership rules, auxiliary-bus quirks, and the special-case cleanup where only port 0 releases the shared SMBus region.
