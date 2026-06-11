# Research: sources/bpf-next/drivers/ata/Kconfig

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/ata/Kconfig`
- **Purpose:** Kconfig menu for libata and ATA/SATA/PATA drivers, feature toggles, and dependency wiring.
- **Important symbols/config:** Top-level `ATA`, shared knobs like `ATA_VERBOSE_ERROR`, `ATA_FORCE`, `ATA_ACPI`, `SATA_PMP`, `ATA_SFF`, and many controller-specific `CONFIG_*` entries including `SATA_ACARD_AHCI`.
- **Dependencies:** Broad kernel config dependencies (`PCI`, `HAS_DMA`, `ACPI`, architecture symbols, etc.).
- **Integration role:** Governs which ATA core pieces and controller drivers are built, including the ACard AHCI driver visible below.
- **Risks:** Dependency chains are dense; selecting one symbol can implicitly pull common core pieces (`SATA_HOST`, `PATA_TIMINGS`, `SCSI`). Build/review work should verify the exact config path for the target driver.
- **Study notes:** For the visible driver, the relevant entry is `SATA_ACARD_AHCI`, which selects `SATA_HOST`.
