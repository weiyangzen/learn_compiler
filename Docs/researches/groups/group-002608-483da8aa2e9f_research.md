## `sources/bpf-next/drivers/net/ethernet/ni/nixge.c`
- Purpose: platform `net_device` driver for National Instruments XGE MAC variants (`ni,xge-enet-2.00` / `3.00`) using AXI DMA rings, optional MDIO bus, PHYLIB link management, ethtool coalescing/LED identify, and NVMEM-backed MAC address loading.
- Important symbols/config: `struct nixge_priv` is the main state container; `struct nixge_hw_dma_bd` models HW DMA descriptors; `TX_BD_NUM=64`, `RX_BD_NUM=128`; jumbo support is fixed around `NIXGE_MAX_JUMBO_FRAME_SIZE`; v2/v3 resource mapping differs in `nixge_of_get_resources()`.
- Data path/integration: `nixge_probe()` allocates Ethernet device, maps registers/IRQs, optionally registers MDIO child bus, resolves `phy-mode` and `phy-handle`, then `register_netdev()`. Runtime path is `ndo_open`/`ndo_stop`, `nixge_start_xmit()` for SG TX, RX IRQ -> NAPI -> `nixge_recv()`, and tasklet-based DMA error recovery.
- Dependencies: Linux platform bus, OF/PHYLIB/MDIO/NVMEM/ethtool/NAPI APIs, DMA coherent allocations for BD rings, streaming DMA mappings for skb payloads.
- Risks: RX refill error path is weak (`dma_mapping_error()` in `nixge_recv()` only logs and keeps going); TX fragment mapping unwind is partial and easy to get wrong; RX descriptors always allocate jumbo-sized buffers, which is simple but memory-heavy; reset/error recovery reuses descriptor memory in-place and depends on strict DMA state assumptions.
- Study notes: MAC programming is split into `NIXGE_REG_MAC_LSB/MSB`; MDIO supports both Clause 22 and Clause 45 through controller registers; coalescing is software-configurable only while interface is down; fixed-link DT handling is explicit in probe/remove.

## `sources/bpf-next/drivers/net/ethernet/nvidia/Kconfig`
- Purpose: Kconfig entry point for NVIDIA Ethernet drivers under `drivers/net/ethernet/nvidia/`.
- Important symbols/config: `NET_VENDOR_NVIDIA` gates the subtree and defaults to `y`; `FORCEDETH` is the only driver option here and builds the nForce Ethernet driver as built-in or module.
- Dependencies: both symbols depend on `PCI`; no extra `select` lines are present, so most feature dependencies are handled in code/common networking config.
- Integration role: this file controls whether `forcedeth.c` can be compiled and surfaced in kernel config UIs.
- Risks/study notes: minimal logic here; practical behavior is mostly that saying `N` to `NET_VENDOR_NVIDIA` hides `FORCEDETH`, but does not itself remove unrelated kernel functionality.

## `sources/bpf-next/drivers/net/ethernet/nvidia/Makefile`
- Purpose: build rule wiring the NVIDIA Ethernet subtree into kbuild.
- Important symbols/config: `obj-$(CONFIG_FORCEDETH) += forcedeth.o`.
- Dependencies/integration: directly binds the `FORCEDETH` Kconfig symbol to compilation of `forcedeth.c`.
- Risks/study notes: no composite objects or conditional subparts; all driver complexity lives in one translation unit.

## `sources/bpf-next/drivers/net/ethernet/nvidia/forcedeth.c`
- Purpose: monolithic PCI driver for reverse-engineered NVIDIA nForce MACs, spanning many hardware generations with per-device capability flags, multiple descriptor formats, PHY init quirks, NAPI RX/TX processing, MSI/MSI-X support, ethtool diagnostics, WOL, suspend/resume, and recovery paths.
- Important symbols/config: `struct fe_priv` owns nearly all runtime state; `driver_data` bitflags (`DEV_HAS_*`, `DEV_NEED_*`) parameterize hardware behavior per PCI ID; descriptor variants are `DESC_VER_1/2/3` with `ring_desc` vs `ring_desc_ex`; module params (`optimization_mode`, `msi`, `msix`, `dma_64bit`, `phy_cross`, `phy_power_down`, `debug_tx_timeout`) materially change behavior.
- Data path/integration: `nv_probe()` sets descriptor version, DMA capabilities, features, rings, MAC ordering workaround, PHY discovery/init, then `register_netdev()`. Open path programs registers, initializes rings, requests IRQs, enables NAPI and link handling. TX is split between legacy and optimized paths (`nv_start_xmit*`), RX between `nv_rx_process*`; NAPI (`nv_napi_poll`) performs TX cleanup, RX delivery, refill, link/error work, and interrupt-mode switching.
- Dependencies: PCI, DMA API, NAPI, ethtool, PHY/MII register access via custom `mii_rw()`, timer infrastructure, per-CPU software stats (`alloc_percpu`, `u64_stats_sync`), PM hooks, VLAN/checksum/TSO feature plumbing.
- Integration role: this is both hardware abstraction and policy engine. It adapts IRQ strategy (throughput/CPU/dynamic), manages PHY vendor workarounds (Realtek/Cicada/Vitesse/Marvell), handles management-unit semaphore ownership, and exposes runtime tuning/self-test surfaces through ethtool.
- Risks: very stateful and concurrency-heavy; multiple locks/timers/IRQ modes interact. Error handling is uneven in some DMA mapping and reconfiguration flows. The driver relies on reverse-engineered register semantics and many device-specific heuristics (`DEV_NEED_TX_LIMIT`, backoff reseeding, link timers, MAC-address reversal workaround), so regressions can be hardware-specific and subtle.
- ABI/binary-tooling relevance: PCI ID table is the compatibility contract; register offsets/bitfields and descriptor layout are effectively the hardware ABI; suspend/resume and shutdown explicitly preserve or restore MAC/PHY state to avoid cross-boot corruption.
- Study notes: read around these clusters first: `pci_tbl` for feature matrix, `nv_probe()` for device setup, `nv_open()/nv_close()` for lifecycle, `nv_start_xmit*` and `nv_rx_process*` for ring semantics, `nv_update_linkspeed()` for MAC/PHY coordination, and `ops` for ethtool surface. A notable detail is that “optimized” mode mostly means descriptor v3 plus different IRQ/RX/TX handling, not a separate driver architecture.

## `sources/bpf-next/drivers/net/ethernet/nxp/Kconfig`
- Purpose: Kconfig entry for the NXP LPC Ethernet MAC driver.
- Important symbols/config: `LPC_ENET` is tristate, depends on `ARCH_LPC32XX || COMPILE_TEST`, and selects `PHYLIB` and `CRC32`.
- Dependencies/integration: enabling this symbol pulls in PHY support and CRC32 automatically and allows building the LPC MAC driver as built-in or module.
- Risks/study notes: narrow platform targeting is explicit; `COMPILE_TEST` allows build coverage outside LPC32xx without implying runtime support.

## `sources/bpf-next/drivers/net/ethernet/nxp/Makefile`
- Purpose: kbuild glue for the NXP Ethernet subtree.
- Important symbols/config: `obj-$(CONFIG_LPC_ENET) += lpc_eth.o`.
- Dependencies/integration: maps the `LPC_ENET` Kconfig symbol to the single driver object.
- Risks/study notes: simple one-object build rule; no additional conditional composition is visible here.
