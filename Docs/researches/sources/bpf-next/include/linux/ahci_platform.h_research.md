# Research: sources/bpf-next/include/linux/ahci_platform.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/ahci_platform.h`
- Purpose: platform-AHCI resource, PHY, clock, reset, regulator, host-init, and PM helper declarations.
- Important symbols/configuration: enable/disable functions for PHYs, clocks, resets, regulators, and grouped resources; `ahci_platform_get_resources()` and `ahci_platform_init_host()` are main setup entrypoints; flags `AHCI_PLATFORM_GET_RESETS` and `AHCI_PLATFORM_RST_TRIGGER`.
- Dependencies/integration: ties `struct ahci_host_priv`, `platform_device`, ATA port templates, and SCSI host templates together.
- Risks: resource sequencing matters but is not encoded in types; callers need to follow correct enable/init/disable order.
- Study notes: this header centralizes the reusable platform glue so board drivers can stay thin.
