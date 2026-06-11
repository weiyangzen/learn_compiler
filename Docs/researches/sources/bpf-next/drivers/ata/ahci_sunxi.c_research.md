# Research: sources/bpf-next/drivers/ata/ahci_sunxi.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_sunxi.c`
- Purpose: Allwinner platform glue with custom PHY initialization, DMA tuning at engine start, and default PMP disablement because direct-attached disks fail with PMP enabled.
- Important symbols/config: module param `enable_pmp` gates `AHCI_HFLAG_NO_PMP`. `ahci_sunxi_phy_init()` is a long magic-register sequence for PHY power-up/calibration. `ahci_sunxi_start_engine()` programs `AHCI_P0DMACR` before setting `PORT_CMD_START`.
- Dependencies/integration: uses `ahci_platform_get_resources(...AHCI_PLATFORM_GET_RESETS)`, generic platform port ops, and overrides `hpriv->start_engine`. Resume re-enables resources, reruns PHY init, then resumes host.
- Risks/quirks: PHY init is opaque and timing-sensitive. Driver forces `AHCI_HFLAG_32BIT_ONLY`, `NO_MSI`, `YES_NCQ`, and conditionally `NO_PMP`; that combination materially shapes behavior. PMP is user-opt-in because of a known reset bug.
- Study notes: the most important local behavior is that DMA tuning happens at engine start, not just once at probe.
