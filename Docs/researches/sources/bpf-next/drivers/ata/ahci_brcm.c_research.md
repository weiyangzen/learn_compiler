# Research: sources/bpf-next/drivers/ata/ahci_brcm.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_brcm.c`
- Purpose: Broadcom SATA3 platform glue driver that configures top-level controller registers, PHY power/reset sequences, endianness, ALPM tuning, and a custom recovery path around the generic platform AHCI host.
- Important symbols/config: `struct brcm_ahci_priv` stores `top_ctrl`, `port_mask`, reset handles, version, and quirks. `ahci_of_match[]` maps DT compatibles to `enum brcm_ahci_version`. `BRCM_AHCI_QUIRK_SKIP_PHY_ENABLE` alters PHY handling for some versions.
- Dependencies/integration: builds on `ahci_platform_get_resources()`, `ahci_platform_enable_*()`, `ahci_platform_init_host()`, and standard `ahci_ops`. Uses reset control, DT resources by name (`top-ctrl`), and optional PHY objects already stored in `hpriv`.
- Risks/quirks: `brcm_ahci_read_id()` does intrusive recovery after IDENTIFY failure by disabling interrupts, power-cycling SATA clocks, resetting PHYs, and reinitializing all PHYs. Version handling changes NCQ and engine behavior. Suspend/resume duplicates parts of generic resume to avoid resource refcount skew.
- Study notes: focus on `brcm_ahci_probe()`, then `brcm_sata_init()`, `brcm_sata_phys_enable()`, and `brcm_sata_alpm_init()`. The driver is a good example of a platform wrapper that mostly delegates host lifecycle to `ahci_platform_*`.
