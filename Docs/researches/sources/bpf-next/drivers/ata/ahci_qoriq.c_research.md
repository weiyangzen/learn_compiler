# Research: sources/bpf-next/drivers/ata/ahci_qoriq.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_qoriq.c`
- Purpose: Freescale/NXP QorIQ platform glue that programs per-SoC PHY/ecc settings and adds an LS1021A hardreset workaround before using a mostly standard AHCI host.
- Important symbols/config: `enum ahci_qoriq_type` selects several PHY/ecc programming templates inside `ahci_qoriq_phy_init()`. `ecc_initialized` is a static cross-device guard so ECC disable is only done once. `ahci_qoriq_hardreset()` preserves/restores `PORT_CMD` and `PORT_IRQ_STAT` for LS1021A erratum A-009042.
- Dependencies/integration: uses OF or ACPI matching, `ahci_platform_*` host lifecycle, and custom port ops inheriting `ahci_ops`. Optional `"sata-ecc"` resource supplies the ECC register window.
- Risks/quirks: global `ecc_initialized` creates cross-instance state; ordering matters if multiple controllers exist. Probe/resume can fail if ECC programming is required but no ECC resource is available. Hardreset workaround is specific to LS1021A only.
- Study notes: the file is primarily a table-driven PHY register writer; the hardreset override is the main libata-facing behavioral change.
