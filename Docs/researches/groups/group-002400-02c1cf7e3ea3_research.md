## `sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.c`
- Full Broadcom BCM7xxx System Port MAC driver implementation: ethtool/WoL/coalescing, RX/TX DMA ring management, NAPI/IRQ handling, PHY integration, DSA queue mapping, probe/remove, and suspend/resume paths.
- Important symbols are the Lite-vs-full register helpers (`rdma_readl`, `tdma_control_bit`), feature setters (`bcm_sysport_set_rx_csum`, `bcm_sysport_set_tx_csum`), RX/TX fast paths (`bcm_sysport_desc_rx`, `bcm_sysport_xmit`, reclaim helpers), lifecycle (`bcm_sysport_open/stop/probe/resume`), and ethtool rule/WoL handlers. Hardware stats are driven by `bcm_sysport_gstrings_stats`, which must match the hardware/UAPI layout defined in the header.
- Depends on phylib, NAPI, DMA mapping, ethtool, devicetree PHY discovery, DSA/Broadcom tag helpers, DIM (`net_dim`), clocks, and the register/structure definitions in `bcmsysport.h` plus `unimac.h`. Integration role is a complete `platform_driver` exposing a `net_device` with per-TX-queue NAPI and optional DSA queue inspection.
- Risks/study notes: this code has many hardware-specific conditionals for `is_lite`; stats indexing in `bcm_sysport_get_stats()` mixes `i` and `j` and is worth careful audit; RX refill failure handling intentionally drops packets but leaves descriptor ownership assumptions implicit; suspend/resume/WoL paths reprogram filters and clocks in a fragile order.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.h`
- Register map and ABI header for System Port: descriptor layout, TX/RX status blocks, offsets/bitfields for TOPCTRL/INTRL2/RXCHK/RBUF/UMAC/GIB/RDMA/TDMA, hardware counter structs, driver-private structs, and MMIO accessor macros.
- Key configuration objects are `struct bcm_sysport_priv`, `struct bcm_sysport_tx_ring`, `struct bcm_sysport_cb`, `struct bcm_sysport_mib`, the ethtool stat descriptors/macros (`STAT_*`), and fixed limits like `TDMA_NUM_RINGS`, `RX_BUF_LENGTH`, `SP_NUM_HW_RX_DESC_WORDS`, and `RXCHK_BRCM_TAG_MAX`.
- It depends on kernel networking types, DIM, VLAN helpers, DSA constants, and `unimac.h`. Integration-wise it is the shared contract that lets `bcmsysport.c` encode descriptors, interpret counters, and access MMIO consistently across full and Lite variants.
- Risks/study notes: many bit positions collide or shift on Lite hardware, so helpers like `tdma_control_bit()` are mandatory; statistics structures must stay layout-synchronized with hardware and with `bcm_sysport_gstrings_stats`; some comments signal non-obvious quirks, especially RDMA offset skew and dual-use RBUF bits.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma-mdio.c`
- BCMA-specific MDIO transport for BGMAC: raw PHY read/write, legacy chip-specific PHY init sequences, `mii_bus` registration, and reset glue.
- Important symbols are `bcma_mdio_phy_read/write`, `bcma_mdio_phy_init`, `bcma_mdio_phy_reset`, and `bcma_mdio_mii_register/unregister`. The `BUILD_BUG_ON` checks pin BGMAC register definitions to BCMA common-core definitions for BCM4706.
- Depends on BCMA core accessors, phylib/mdiobus/of_mdio, and `struct bgmac` from `bgmac.h`. It integrates under `bgmac-bcma.c`, which creates the bus and later uses phylib on top of it.
- Risks/study notes: legacy PHY init is hard-coded by chip/package rather than PHY ID; timeout handling returns `0xffff` or `-ETIMEDOUT`, so callers must treat failures carefully; write path pokes MDIO interrupt status in a somewhat ad hoc way.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-bcma.c`
- BCMA transport/bus binding for the generic BGMAC core: maps BCMA register access into `struct bgmac` ops, discovers MAC/PHY settings from SPROM/DT, sets feature flags by chip revision, registers MDIO when needed, and invokes common `bgmac_enet_probe/remove`.
- Key symbols are the bus op wrappers (`bcma_bgmac_*`), `bcma_phy_connect`, feature selection in `bgmac_probe`, and the `bcma_driver` table for `BCMA_CORE_4706_MAC_GBIT` and `BCMA_CORE_MAC_GBIT`.
- Depends on BCMA/SPROM, DT MAC lookup, the MDIO helper file, and the generic implementation in `bgmac.c`. Integration role is thin platform adaptation: it fills function pointers and feature bits, then hands control to the common driver.
- Risks/study notes: feature selection is heavily chipset/package gated and easy to regress; probe path mixes DT, SPROM, fixed-link fallback, and special BCM4706 common-core access; PCI hosttype is explicitly unsupported.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac-platform.c`
- Platform-device binding for the same generic BGMAC core, used on AMAC/NSP/NS2 style DT-described SoCs instead of BCMA.
- Important symbols are the MMIO/IDM access wrappers, clock enable logic via `BCMA_IOCTL`-style registers, optional NICPM speed programming (`bgmac_nicpm_speed_set`), `platform_phy_connect`, and `bgmac_probe/remove` with optional `idm_base` and `nicpm_base` resources.
- Depends on devicetree resources, phylib, `bgmac.c`, and the register/feature definitions from `bgmac.h`. It integrates by populating the `struct bgmac` ops table and then calling `bgmac_enet_probe`.
- Risks/study notes: several callbacks are intentionally `WARN_ON` stubs because those paths should not occur on this transport; `idm_base` and `nicpm_base` are optional and materially change behavior; if no `phy-handle` exists the code forces a fixed-link direct-connect model plus `FORCE_SPEED_2500`.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.c`
- Common BGMAC Ethernet driver core: DMA descriptor/ring allocation and refill, TX/RX data path, chip reset/init, NAPI/IRQ flow, netdev ops, ethtool stats, PHY adjustment, and reusable probe/suspend/resume helpers shared by BCMA and platform frontends.
- Key symbols are the DMA helpers (`bgmac_dma_*`), chip programming helpers (`bgmac_chip_reset/init/enable`, `bgmac_miiconfig`, `bgmac_mac_speed`), IRQ/NAPI (`bgmac_interrupt`, `bgmac_poll`), `bgmac_enet_probe/remove/suspend/resume`, and the generic alloc/PHY-connect helpers. `feature_flags` from `bgmac.h` control most hardware variation.
- Depends on phylib/fixed PHY, DMA API, NAPI, NVRAM access, DSA awareness, BCMA-style register model via callback ops, and `unimac.h`. Integration role is the real MAC engine used by both `bgmac-bcma.c` and `bgmac-platform.c`.
- Risks/study notes: only queue 0 is used for active TX/RX even though up to 4 TX rings exist; checksum offload is handled in software via `skb_checksum_help()` rather than hardware offload; error paths around DMA mapping and poisoned RX buffers are subtle and worth studying for lifetime correctness.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bgmac.h`
- Shared BGMAC hardware/driver header: register map, DMA descriptor bits, feature flags, ring sizes, RX buffer geometry, driver structs, and transport abstraction callbacks.
- Important symbols are `struct bgmac`, `struct bgmac_dma_ring`, `struct bgmac_dma_desc`, `struct bgmac_slot_info`, the `BGMAC_FEAT_*` matrix, and inline accessors (`bgmac_read/write`, `bgmac_umac_*`, `bgmac_idm_*`, `bgmac_phy_connect`).
- Depends on `unimac.h` and generic netdevice types. It integrates the BCMA/platform frontends with the common core by standardizing the callback surface and shared state layout.
- Risks/study notes: RX/TX slot arrays are dimensioned using `BGMAC_RX_RING_SLOTS`, so TX rings carry oversized slot storage; `BGMAC_FEAT_IDM_MASK` is a behavior flag despite the name reading like a mask; buffer offset constants (`BGMAC_RX_BUF_OFFSET`, `BGMAC_RX_FRAME_OFFSET`) encode non-obvious DMA/header alignment assumptions.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/Makefile`
- Build manifest for the new `CONFIG_BNGE` driver, producing `bng_en.o` from core, HWRM, netdev, tx/rx, link, devlink, auxiliary-device, and resource-management objects.
- Important configuration point is the object list order: `bnge_core.o` anchors PCI probe/remove, while `bnge_auxr.o`, `bnge_devlink.o`, `bnge_ethtool.o`, and others layer features on top.
- Integration role is purely kbuild wiring, but it also documents the intended module decomposition and the visible subsystem boundaries.
- Study note: this subset omits several listed source files, so cross-file understanding of BNGE is partial here.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge.h`
- Primary BNGE driver header: device identity/versioning, firmware capability bits, queue/RSS/PHY feature constants, the central `struct bnge_dev`, auxiliary-device wrapper types, and doorbell helpers.
- Key symbols are `struct bnge_dev`, `struct bnge_pf_info`, `enum BNGE_FW_CAP_*`, `enum BNGE_EN_*`, `enum BNGE_RSS_CAP_*`, `bnge_is_roce_en`, `bnge_is_agg_reqd`, `bnge_writeq`, and `bnge_db_write`. `struct bnge_dev` aggregates PCI/MMIO, HWRM state, resource counts, link state, devlink-visible strings, and auxiliary-device state.
- Depends on Broadcom HSI (`linux/bnge/hsi.h`), plus `bnge_rmem.h`, `bnge_resc.h`, and `bnge_auxr.h`; `bnge_is_agg_reqd()` also depends on a `struct bnge_net` definition not shown here. This header is the shared ABI across all BNGE source files.
- Risks/study notes: many fields are firmware-populated and cross-coupled with unseen modules; `bnge_is_agg_reqd()` reaches into netdev private state from a device-level header; 32-bit doorbell writes rely on a spinlock for atomicity, which is correctness-critical for HW command ordering.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.c`
- Implements BNGE’s auxiliary-bus integration, apparently to expose RDMA/ROCE-facing resources from the Ethernet PF to another driver.
- Important symbols are `bnge_register_dev/unregister_dev`, `bnge_send_msg`, and the auxiliary-device lifecycle helpers (`bnge_rdma_aux_device_init/add/del/uninit`). `bnge_set_auxr_dev_info()` exports BAR, MSI-X, PF port, stats-size, and feature flags into `struct bnge_auxr_dev`.
- Depends on PCI driver data ownership, `bnge_auxr.h`, HWRM request helpers, kernel `auxiliary_bus`, and resource predicates like `bnge_aux_has_enough_resources()` not shown here. Integration role is sidecar capability sharing after PCI probe and before/after IRQ/netdev setup.
- Risks/study notes: lifetime is delicate because release frees nested allocations and clears `bd->auxr_dev`; `bnge_send_msg()` copies arbitrary HWRM payloads and trusts `resp_len` from firmware; resource registration is serialized with both `netdev_lock()` and a mutex, suggesting race sensitivity with netdev teardown/open.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_auxr.h`
- Public header for the BNGE auxiliary/RDMA bridge, defining shared message/MSI-X/resource structures and exported registration APIs.
- Key symbols are `struct bnge_msix_info`, `struct bnge_fw_msg`, `struct bnge_auxr_info`, `struct bnge_auxr_dev`, capability flags `BNGE_ARDEV_*`, and the four auxiliary lifecycle functions plus `bnge_send_msg`.
- Depends on the auxiliary bus and on `struct bnge_dev` from `bnge.h`. Integration role is a contract between the L2 BNGE driver and any auxiliary consumer that binds to the `"rdma"` auxiliary device.
- Risks/study notes: `struct bnge_auxr_dev` exposes raw BAR and doorbell sizing information directly to consumers; `en_state` mirrors BNGE internal state bits, so consumers are coupled to BNGE state conventions.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_core.c`
- Main PCI probe/remove/shutdown flow for BNGE: enables PCI, maps BARs, initializes HWRM resources, registers with firmware, registers devlink, sets default network config, sets up auxiliary RDMA device support, allocates IRQs/netdev, and tears everything down in reverse order.
- Important symbols are `bnge_probe_one`, `bnge_remove_one`, `bnge_fw_register_dev`, `bnge_fw_unregister_dev`, `bnge_func_qcaps`, `bnge_func_qrcaps_qcfg`, and the PCI ID table currently containing only Broadcom `0x1780` (`BCM57708`). `bnge_aux_registered()` is a small state query exported within the driver.
- Depends on devlink, HWRM/HWRM-lib, link config, resource allocators, IRQ/netdev helpers, and the auxiliary layer. Integration role is module entrypoint and overall orchestrator for the new ThorUltra NIC stack.
- Risks/study notes: probe sequencing is strict and failure unwinding is extensive; `dma_set_mask_and_coherent()` return value is ignored; much behavior depends on unseen helpers, so studying real device bring-up requires following HWRM/resource/netdev modules next.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_db.h`
- Small doorbell-format header for BNGE, defining the 64-bit doorbell bit layout and the per-doorbell descriptor structure.
- Important symbols are the `DBR_*` shift/type constants, `struct bnge_db_info`, and helper macros `DB_EPOCH` and `DB_RING_IDX`, which combine producer index and epoch/toggle semantics into hardware doorbell values.
- Depends on callers using `bnge_db_write()` from `bnge.h`. Integration role is low-level ABI glue between queue state and MMIO doorbell writes.
- Risks/study notes: correctness depends on masks/shifts matching hardware exactly; there is no validation in the macros, so ring index overflow or wrong `db_epoch_mask` setup will silently generate bad doorbells.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.c`
- Devlink support for BNGE: alloc/free/register hooks and a fairly rich `info_get` implementation that reports DSN, VPD board IDs/serials, ASIC identifiers, running/stored firmware package versions, and HWRM API versioning.
- Key symbols are `bnge_devlink_alloc/free/register/unregister`, `bnge_devlink_info_get`, `bnge_vpd_read_info`, and the helper `bnge_dl_info_put`. It uses both cached `ver_resp` from HWRM version-get and fresh `bnge_hwrm_nvm_dev_info()` queries.
- Depends on PCI VPD helpers, devlink core, unaligned helpers for DSN formatting, and HWRM library calls. Integration role is management-plane metadata exposure initialized during core probe.
- Risks/study notes: `bnge_dl_info_put()` explicitly suppresses NCSI/ROCE keys despite building version strings for them; fixed-size string handling uses `strncat`/`snprintf`, so version truncation is possible but bounded; stored firmware reporting depends on a firmware flag check.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.h`
- Minimal devlink header defining the version namespace enum and the alloc/free/register/unregister prototypes used by `bnge_core.c`.
- Important symbol is `enum bnge_dl_version_type`, which distinguishes fixed/running/stored version reporting in `bnge_devlink.c`.
- Integration role is straightforward interface separation for the devlink submodule.
- Study note: no private structs are exposed here, so the devlink implementation intentionally keeps its internal helpers local.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.c`
- BNGE ethtool implementation covering link reset, pause parameters, a large stats namespace (ring, TPA, port, extended port, per-priority remaps), and standard ETH PHY/MAC/control/pause/RMON statistic exporters.
- Important symbols are `bnge_get_num_stats`, `bnge_get_ethtool_stats`, `bnge_get_strings`, `bnge_get_pauseparam/set_pauseparam`, `bnge_nway_reset`, and `bnge_set_ethtool_ops`. The many `BNGE_*_STATS_*` macros map firmware/HW stats layouts into ethtool string/value arrays.
- Depends on a substantial unseen `struct bnge_net`/ring/statistics model, HWRM link-setting helpers, and capability macros like `BNGE_PHY_CFG_ABLE`, `BNGE_FLAG_PORT_STATS`, `BNGE_GET_RX_PORT_STATS64`, etc. Integration role is the user-facing observability and link-control layer bound to the BNGE netdev.
- Risks/study notes: this file is tightly coupled to external structure layouts and macro-generated offsets not visible here; stats counts and string order must remain perfectly synchronized; per-priority stats rely on `pri2cos_valid` and `pri2cos_idx[]`, so misprogrammed QoS mapping will surface as misleading counters.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.h`
- Tiny header exporting only `bnge_set_ethtool_ops()` for the BNGE netdev setup path.
- Integration role is to keep ethtool registration separate from the larger netdev implementation.
- Study note: the small surface area suggests most ethtool state is expected to live in `struct bnge_net`/`struct bnge_dev`, not in private ethtool-only types.
