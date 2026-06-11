# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_platform.c

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_platform.c`
Purpose: platform-driver glue for SXGBE: DT parsing, resource mapping, IRQ discovery, MAC-address retrieval, PM hooks, and platform-driver registration.

- Important symbols/config: `sxgbe_probe_config_dt()`, `sxgbe_platform_probe()`, `sxgbe_platform_remove()`, `sxgbe_dt_ids`, and `sxgbe_register_platform()/sxgbe_unregister_platform()`.
- Dependencies: OF helpers (`of_get_phy_mode`, `of_alias_get_id`, `irq_of_parse_and_map`, `of_get_ethdev_address`), platform APIs, and core driver entrypoints `sxgbe_drv_probe()` / `sxgbe_drv_remove()`.
- Integration role: owns board-specific setup and hands a populated `sxgbe_plat_data` plus MMIO base to the core driver. It also populates per-queue IRQ numbers used later by `sxgbe_open()`.
- Visible risks: `sxgbe_platform_probe()` initializes `ndev` from `platform_get_drvdata()` before drvdata is set, then calls `sxgbe_drv_remove(ndev)` on failure, which looks wrong and can dereference NULL/stale state; successful remove path does not visibly dispose the IRQ mappings returned by `irq_of_parse_and_map()`.
- Study notes: DT parsing here is minimal: it only fills interface mode, bus id, and DMA burst parameters. PHY address, IRQ policy, and many optional platform knobs are expected to arrive via broader platform data structures.
