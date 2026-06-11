# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_platform.c`
- Purpose: platform-bus glue and device-tree parsing for non-PCI stmmac deployments.
- Important symbols: `stmmac_probe_config_dt()` is the main DT parser; `stmmac_axi_setup()`, `stmmac_mtl_setup()`, `stmmac_mdio_setup()`, and `stmmac_get_platform_resources()` populate AXI/queue/MDIO/resource state.
- Configuration handled: PHY mode, MAC address, bus ID, FIFO depths, DMA burst knobs, AXI OSR/burst lengths, queue schedulers and per-queue routing/weights, clocks/resets, TSO, PMT, multicast/unicast filter sizing, max speed/MTU-related values.
- Dependencies: OF helpers, MDIO/PHY helpers, clock/reset frameworks, runtime PM, and common core hooks like `stmmac_dvr_probe/remove`, suspend/resume, and queue/IRQ constants from `stmmac.h`.
- Integration role: converts DT/platform resources into `plat_stmmacenet_data` and `stmmac_resources`, then hands control to `stmmac_pltfr_probe()`. Also provides PM ops and devm wrappers for easier wrapper-driver usage.
- Risks: many compatibility branches encode hardware generation behavior inline; mis-specified DT properties can silently fall back to defaults. `stmmac_mtl_setup()` requires child-node count to match queue count exactly, otherwise probe fails with `-EINVAL`.
- Study notes: MDIO creation preserves legacy “scan the bus if no explicit phy/fixed-link” behavior; IRQ discovery stops on first missing per-queue IRQ and leaves the rest zeroed; suspend/resume clock ordering matters because PTP ref clock and runtime PM are managed separately.
