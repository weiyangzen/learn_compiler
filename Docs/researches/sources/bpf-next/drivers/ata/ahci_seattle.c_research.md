# Research: sources/bpf-next/drivers/ata/ahci_seattle.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_seattle.c`
- Purpose: AMD Seattle AHCI platform driver with optional SGPIO LED/enclosure-management support layered on top of standard AHCI operation.
- Important symbols/config: `struct seattle_plat_data` stores the SGPIO register window. `seattle_transmit_led_message()` translates AHCI enclosure-management LED messages into per-port SGPIO bits. Two `ata_port_info` variants distinguish plain AHCI from EM-enabled operation.
- Dependencies/integration: uses ACPI match only, generic `ahci_platform_*`, and AHCI EM flags/structures from `ahci.h` such as `EM_MSG_LED_*` and `ahci_em_priv`.
- Risks/quirks: SGPIO support is opportunistic; if resource 1 or port count bits are absent, the driver silently falls back to non-EM behavior. LED state is stored under `ap->lock`, so any EM protocol changes would need concurrency review.
- Study notes: this is a narrow example of extending AHCI through `.transmit_led_message` rather than transport or reset behavior.
