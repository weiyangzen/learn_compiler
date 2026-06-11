# Research: sources/bpf-next/drivers/ata/ahci_platform.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_platform.c`
- Purpose: generic non-PCI AHCI platform driver that acquires standard resources, applies a small number of compatibility quirks, and activates the common AHCI platform port operations.
- Important symbols/config: two static `ata_port_info` variants, one with `ATA_FLAG_NO_LPM` for specific ACPI IDs. `ahci_probe()` is intentionally short: get resources, enable them, apply Hisilicon flags, choose port info from match data, initialize host.
- Dependencies/integration: central dependency for many glue drivers through `ahci_platform_*` APIs, but this file itself is also a concrete driver for `generic-ahci` and compatible nodes/ACPI class devices.
- Risks/quirks: only a narrow set of platform quirks are handled here; everything else must be done by dedicated glue drivers. `device_get_match_data()` on ACPI can change port policy without obvious local code.
- Study notes: this is the clean baseline implementation; compare other platform drivers against it to see what each SoC-specific file adds.
