## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_pf.c`
- Purpose: ENETC revision 4 PF driver. It probes the PF PCI function, reads hardware capabilities, initializes NTMP/CBDR-backed table management, configures SIs/rings/MSI-X/VLAN behavior, creates the PF netdev, and implements ENETC4-specific phylink/MAC control.
- Important symbols/configuration: `enetc4_get_port_caps()` populates `struct enetc_port_caps`; `enetc4_default_rings_allocation()` spreads RX/TX BDRs across PF/VFs; `enetc4_pf_set_uc_exact_filter()` and MAFT helpers use NTMP MAFT entries for unicast exact match with hash fallback; `enetc4_pl_mac_link_up/down()` manage port speed, pause, half-duplex flow control, and graceful MAC stop/start; `enetc4_ndev_ops` and `enetc_pl_mac_ops` are the main Linux integration points.
- Dependencies/integration: depends heavily on `enetc_pf_common.*` for MAC, MDIO, phylink, RSS key, VLAN helpers; on `enetc_cbdr.c`/`ntmp.c` via `enetc4_setup_cbdr()`, `ntmp_maft_*`, `ntmp_rsst_*`; on common ENETC core helpers (`enetc_open`, `enetc_configure_si`, `enetc_alloc_msix`, `enetc_get_driver_data`, `enetc_get_si_caps`); exports ENETC4 RSS ops through `enetc4_psi_ops`.
- Risks/study notes: MAFT capacity is explicitly tiny, so multicast always stays hash-based and unicast may fall back to hash under pressure; RX mode changes are deferred to a workqueue and take `rtnl_lock()`, so ordering with remove/shutdown matters; pseudo-MAC and QBU branches change link/MAC programming substantially; ENETC4 uses different register layout/semantics than rev1, so similarly named operations are not interchangeable.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_cbdr.c`
- Purpose: control buffer descriptor ring support for both legacy ENETC command rings and ENETC4 NTMP-backed rings, plus helpers for MAC filter, RFS, and RSS commands.
- Important symbols/configuration: `enetc_setup_cbdr()` allocates and enables the legacy CBDR; `enetc4_setup_cbdr()` instead builds `struct ntmp_user` state and delegates to `ntmp_init_cbdr()`; `enetc_send_cmd()` is the synchronous legacy command path with polling and cleanup; `enetc_set_mac_flt_entry()`, `enetc_set_fs_entry()`, `enetc_get/set_rss_table()` are the higher-level command wrappers; ENETC4 RSS paths are redirected to `ntmp_rsst_query_entry()` / `ntmp_rsst_update_entry()`.
- Dependencies/integration: uses register definitions and descriptor formats from `enetc_hw.h`; legacy callers include PF/VF and ethtool classifier code; ENETC4 callers use the NTMP user embedded in `struct enetc_si`.
- Risks/study notes: legacy command submission busy-waits with `udelay()` because callers may hold `rtnl_lock()`; MAC filter write path does direct unaligned casts in `enetc_set_mac_flt_entry()`, unlike the safer unaligned helpers used elsewhere; there are effectively two management planes here, and callers must pick the correct one by hardware revision.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ethtool.c`
- Purpose: ethtool implementation for PF, VF, and ENETC4 PPM devices: registers/stat dumps, RSS configuration, flow classification, coalescing, timestamping, wake-on-LAN, pause parameters, and MAC Merge state.
- Important symbols/configuration: large static register/counter tables drive `get_regs`, `get_strings`, and `get_ethtool_stats`; rev1 vs rev4 paths split in helpers like `enetc4_pf_get_ethtool_stats()`, `enetc4_mac_stats()`, `enetc4_rmon_stats()`; RSS control uses `si->ops->get_rss_table/set_rss_table`; flow steering uses `enetc_set_cls_entry()` plus `enetc_set_fs_entry()`; MAC Merge support centers on `ENETC_MMCSR`, `enetc_get_mm()`, `enetc_set_mm()`, and `enetc_mm_link_state_update()`.
- Dependencies/integration: depends on `enetc_hw.h` register map, phylink helpers, PTP discovery, and the PF/VF `si->ops` RSS backend chosen at probe time; `enetc_pf_common.c` installs the right `ethtool_ops` through `drvdata->eth_ops`.
- Risks/study notes: stats availability depends on PF/VF role, revision, pseudo-MAC state, and QBU capability; MAC Merge state is partly polled because hardware lacks a notification path; RSS key access is PF-only and uses different base registers by revision; flow classification support is limited to a subset of ethtool flow types and ignores some fields like ToS with warnings.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_hw.h`
- Purpose: central ENETC hardware ABI header: register offsets, bitfields, descriptor layouts, helper macros, inline MMIO accessors, and shared command structures.
- Important symbols/configuration: defines SI/port/global register blocks, BDR register macros, rev identifiers (`ENETC_REV_1_0`, `ENETC_REV_4_1`, `ENETC_REV_4_3`), MAC/port counters, MMCSR/QBU fields, CBD formats (`struct enetc_cbd`, `struct enetc_cmd_rfse`), TX/RX BD unions, and helper accessors like `enetc_port_rd()`, `enetc_txbdr_wr()`, `enetc_load_primary_mac_addr()`.
- Dependencies/integration: included across essentially the whole ENETC driver family; MDIO erratum handling is embedded here via `enetc_mdio_lock` and `enetc_has_err050089`; newer ENETC4 code still reuses older generic helpers where register layout allows it.
- Risks/study notes: this header mixes rev1 and rev4 definitions, so call sites must select the right constants; some helpers use raw MMIO without endian/unaligned wrappers because hardware ABI is fixed; descriptor unions and bit encodings are ABI-critical and any structural drift would break firmware/hardware interaction.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.c`
- Purpose: platform driver for the Integrated Endpoint Register Block, used as persistent pre-boot configuration for shared FIFO settings that PF drivers inherit after FLR.
- Important symbols/configuration: `enetc_ierb_register_pf()` computes and programs TX byte credit, TX allocation, and RX credit using `ENETC_MAC_MAXFRM_SIZE`; `enetc_ierb_probe()` sets free buffer depletion threshold (`ENETC_RESERVED_FOR_ICM`) and publishes driver data.
- Dependencies/integration: PF probe in `enetc_pf.c` optionally registers with this driver via DT lookup; uses `enetc_pf_to_port()` and IERB-specific offsets, but otherwise stays separate from the main PCI netdev logic.
- Risks/study notes: behavior is board/platform dependent and assumes pre-boot ownership semantics; if the platform driver is absent or DT is stale, PF probe continues with only a warning; formulas are documented inline and are important for jumbo frame safety and intelligent-drop behavior.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ierb.h`
- Purpose: tiny optional interface for IERB registration.
- Important symbols/configuration: `enetc_ierb_register_pf()` is declared when `CONFIG_FSL_ENETC_IERB` is enabled, otherwise an inline stub returns `-EOPNOTSUPP`.
- Dependencies/integration: used by `enetc_pf.c` so the PF driver can compile regardless of IERB support.
- Risks/study notes: the stub means lack of IERB support is a runtime soft failure, not a build failure.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_mdio.c`
- Purpose: low-level clause 22/clause 45 MDIO accessors for ENETC external/internal MDIO blocks plus a minimal `enetc_hw` allocator.
- Important symbols/configuration: MDIO register offsets are local to this file; `ENETC_EMDIO_CFG` encodes hold, clock divider, and negative-edge behavior; `enetc_mdio_read/write_c22/c45()` serialize operations by polling `MDIO_CFG_BSY`; `enetc_hw_alloc()` allocates a hardware wrapper with only `port` initialized.
- Dependencies/integration: uses `enetc_port_rd_mdio()`/`enetc_port_wr_mdio()` from `enetc_hw.h`, which embed the LS1028A erratum locking scheme; bus setup is done by `enetc_pf_common.c` and `enetc_pci_mdio.c`.
- Risks/study notes: reads return `0xffff` on MDIO read error rather than a negative errno; timing constants are fixed in the file; only `hw->port` is required here, so callers must not assume `reg/global` are valid on objects created by `enetc_hw_alloc()`.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_msg.c`
- Purpose: PF-side SR-IOV mailbox transport for VF-to-PF management commands.
- Important symbols/configuration: `enetc_msg_psi_init()` allocates per-VF DMA mailboxes, installs the SI interrupt handler, and enables message-receive interrupts; `enetc_msg_task()` drains `ENETC_PSIMSGRR`, dispatches with `enetc_msg_handle_rxmsg()`, and writes completion status back; `enetc_msg_alloc_mbx()` programs the receive buffer addresses exposed to VFs.
- Dependencies/integration: used from PF SR-IOV configuration in `enetc_pf.c`; command decode is implemented there as well; relies on SI MSI-X vector 0 and register definitions from `enetc_hw.h`.
- Risks/study notes: workqueue-based processing avoids doing mailbox handling in IRQ context; there is no broad command surface here, only transport and dispatch; error recovery is simple, mostly by returning message status and freeing buffers on teardown.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pci_mdio.c`
- Purpose: standalone PCI driver exposing the central MDIO device as a Linux `mii_bus`.
- Important symbols/configuration: matches Freescale and NETC eMDIO PCI IDs; `enetc_pci_mdio_probe()` maps BAR0, allocates `struct enetc_hw` and `mii_bus`, enables the device, requests BAR0, optionally enables ERR050089 mitigation, then registers the bus from OF; `DEFINE_STATIC_KEY_FALSE(enetc_has_err050089)` owns the global erratum flag.
- Dependencies/integration: reuses low-level MDIO ops from `enetc_mdio.c` and erratum-aware accessors from `enetc_hw.h`; the static key affects all ENETC register accessors that consult it.
- Risks/study notes: probe issues `pcie_flr(pdev)` before enable/registration; lifetime is split between devm allocations and explicit `iounmap`/PCI region teardown; the erratum flag is global, so multiple MDIO devices share one enable/disable reference path.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.c`
- Purpose: revision 1 PF PCI/netdev driver. It performs PF probe, CBDR initialization, port/RSS/RFS setup, SR-IOV mailbox support, rev1 MAC/VLAN/filter handling, phylink integration, and QoS offload wiring.
- Important symbols/configuration: `enetc_psi_create()` wraps PCI probe plus CBDR/RFS/RSS memory initialization; `enetc_configure_port()` programs rev1 MAC defaults, SI config, RFS sharing, VLAN promisc, and port enable; `enetc_pf_set_rx_mode()` maintains exact/hash MAC filters; `enetc_sriov_configure()` enables mailbox transport and PCI SR-IOV; `enetc_pf_setup_tc()` routes tc setup to MQPRIO/TAPRIO/CBS/ETF/PSFP.
- Dependencies/integration: depends on `enetc_pf_common.*` for MAC address setup, MDIO, phylink, netdev defaults; on `enetc_msg.c` for VF messaging; on `enetc_ierb.*` optionally; on `enetc_qos.c` and MAC Merge helpers for advanced QoS.
- Risks/study notes: rev1-specific behavior includes IERB registration, legacy CBDR control path, and richer tc/XDP support than the ENETC4 PF file shown here; VLAN isolation can be blocked by `ENETC_ERR_VLAN_ISOL`; filter code assumes a small reserved exact-match layout and falls back to hash on failure.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.h`
- Purpose: shared PF data structures and PF-side interfaces.
- Important symbols/configuration: `struct enetc_pf` holds VF state, MAC filters, message mailboxes, VLAN filter state, MDIO/PCS/phylink objects, capabilities, ops table, and ENETC4 MAFT entry count; `struct enetc_port_caps` captures port resource counts and half-duplex support; `struct enetc_pf_ops` abstracts revision-specific operations such as SI MAC access, PCS lifecycle, and PSFP enablement.
- Dependencies/integration: included by both `enetc_pf.c` and `enetc4_pf.c` plus common helpers; `phylink_to_enetc_pf()` is the bridge used by phylink callbacks.
- Risks/study notes: the struct mixes rev1 and rev4 needs, so some members are only meaningful on one path; `ENETC_MAX_NUM_MAC_FLT` is sized from max VFs and address types, not from runtime hardware capacity.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.c`
- Purpose: common PF/ENETC4 helper layer for MAC programming, netdev feature setup, MDIO/PCS/phylink creation, default RSS key generation, and VLAN hash filtering.
- Important symbols/configuration: `enetc_setup_mac_addresses()` applies DT MAC, bootloader MAC, or random fallback to PF and VFs through revision-specific PF ops; `enetc_pf_netdev_setup()` installs netdev ops, ethtool ops, standard offloads, XDP/PSFP gating, and primary MAC; `enetc_mdiobus_create()` optionally creates external MDIO plus internal PCS MDIO; `enetc_vlan_rx_add_vid()` / `enetc_vlan_rx_del_vid()` maintain a 64-bit hashed VLAN filter bitmap.
- Dependencies/integration: relies on `enetc_pf_ops` from the active PF implementation, MDIO accessors from `enetc_mdio.c`, PCS hooks from either rev1 or rev4 PF, and ethtool ops from driver data; both PF drivers call into it heavily.
- Risks/study notes: supported phylink interfaces are narrower than “all possible” hardware modes in the code shown; VLAN filtering is hash-based, so collisions are inherent; feature enabling is revision-gated, notably advanced/XDP/PSFP paths only for rev1 in this code.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.h`
- Purpose: declarations for the PF common helper layer plus a small revision helper.
- Important symbols/configuration: exposes MAC setup, netdev setup, MDIO/phylink lifecycle, RSS key init, VLAN add/remove, and `enetc_get_ip_revision()` which reads `ENETC_G_EIPBRR0`.
- Dependencies/integration: included by both PF implementations.
- Risks/study notes: `enetc_get_ip_revision()` assumes `hw->global` is mapped, so it is PF-only by construction.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_ptp.c`
- Purpose: PCI driver for the ENETC PTP clock device using the `ptp_qoriq` support library.
- Important symbols/configuration: `enetc_ptp_caps` describes supported timestamping/clock operations; `enetc_ptp_probe()` enables the PCI function, sets DMA mask, requests memory, maps BAR0, allocates one MSI-X vector, requests IRQ, and calls `ptp_qoriq_init()`; `enetc_ptp_remove()` frees the clock and PCI resources.
- Dependencies/integration: separate PCI function matched on `ENETC_DEV_ID_PTP`; other ethtool paths discover the PHC index indirectly via OF or PCI topology rather than calling into this file.
- Risks/study notes: probe skips disabled OF nodes; only one IRQ vector is allocated; the file is self-contained and does not participate in the PF/VF netdev lifecycle.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_qos.c`
- Purpose: QoS/tc offload implementation for rev1-class ENETC: TAPRIO/Qbv, CBS, ETF/TSD, and PSFP/802.1Qci stream identification/filtering/gating/metering.
- Important symbols/configuration: `enetc_setup_tc_taprio()` programs gate control lists through CBD commands and toggles `ENETC_PTGCR_TGE`; `enetc_setup_tc_cbs()` computes bandwidth and hi-credit register values; `enetc_setup_tc_txtime()` toggles `ENETC_PTCTSDR`; PSFP state is managed through global `epsfp` and helpers like `enetc_streamid_hw_set()`, `enetc_streamfilter_hw_set()`, `enetc_streamgate_hw_set()`, `enetc_flowmeter_hw_set()`, `enetc_psfp_parse_clsflower()`.
- Dependencies/integration: uses legacy CBDR command path and many hardware table structures from `enetc_hw.h`; called from PF netdev `.ndo_setup_tc`; interacts with MAC Merge and scheduler speed state in `priv`.
- Risks/study notes: PSFP state is global static, not per-device, so multi-port coordination relies on `dev_bitmap` and shared lists/bitmaps; only a constrained flower action/match subset is offloaded; TSD and Qbv are explicitly mutually exclusive in hardware; many resource limits come from `priv->psfp_cap` and hardware table sizes.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_vf.c`
- Purpose: revision 1 VF PCI/netdev driver, including VF-side mailbox requests to the PF for primary MAC changes.
- Important symbols/configuration: `enetc_msg_vsi_send()` writes the VF mailbox DMA pointer and waits for PF completion; `enetc_vf_set_mac_addr()` sends `ENETC_MSG_CMD_MNG_MAC`; `enetc_vf_probe()` performs standard PCI probe, allocates a legacy CBDR, SI resources, MSI-X, and the netdev; `enetc_vf_netdev_setup()` installs a narrower feature set than PF.
- Dependencies/integration: pairs with PF mailbox handling from `enetc_msg.c` and `enetc_pf.c`; uses legacy `enetc_setup_cbdr()` and common core helpers for SI configuration, TX/RX, ethtool, and timestamps.
- Risks/study notes: VF revision is hardcoded to `ENETC_REV_1_0` in this file; mailbox DMA for the last message is retained in `si->msg` and freed on remove or on the next send; VF tc support is limited to MQPRIO.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/netc_blk_ctrl.c`
- Purpose: platform pre-initialization driver for NETC blocks on i.MX94/i.MX95: programs NETCMIX protocol selection, IERB fields, timer routing, MDIO PHY addresses, performs IERB unlock/relock with warm reset, and populates child devices afterward.
- Important symbols/configuration: platform-specific `netc_devinfo` tables choose `imx95_*` or `imx94_*` init flows; `netc_get_link_mii_protocol()` maps `phy-mode` to NETCMIX encoding; `netc_ierb_init()` handles PRB lock state and warm reset; i.MX95 init programs FAUXR/LDID layout and timer defaults, while i.MX94 init mainly routes ENETC-to-timer associations and PHY addresses; debugfs exposes PRB lock/state.
- Dependencies/integration: drives boot ordering for all NETC child devices via `of_platform_populate()` after block init; uses DT topology and PCI BDFs encoded in child `reg` properties; works with IERB/PRB/NETCMIX hardware blocks, not the PCI ENETC functions directly.
- Risks/study notes: this file is highly DT- and SoC-specific; many failures are fatal because later child probe depends on this pre-init; incorrect PHY address or timer mapping can silently misroute MDIO/PTP behavior; IERB locking is stateful and polled.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp.c`
- Purpose: NTMP 2.0 library for ENETC4-style table management over a generic NETC CBDR, currently implementing MAFT and RSST operations.
- Important symbols/configuration: `ntmp_init_cbdr()` allocates a 128-byte-aligned ring plus per-entry software CBD metadata and enables the ring; `netc_xmit_ntmp_cmd()` submits one command synchronously and validates writeback status; `ntmp_maft_add/query/delete_entry()` manage MAC address filter table entries; `ntmp_rsst_update/query_entry()` manage the fixed 64-entry RSS table; request/response headers are built by `ntmp_fill_request_hdr()` and related helpers.
- Dependencies/integration: ENETC4 PF code uses this through `struct ntmp_user` and `enetc4_setup_cbdr()`; relies on `linux/fsl/netc_global.h` types/register helpers and private NTMP header definitions not shown here.
- Risks/study notes: ring usage is mutex-protected and currently assumes a single command ring; data buffers are separately DMA-allocated per command and aligned to 32 bytes; only a small table subset is implemented in the visible code, but the helper structure clearly anticipates more NTMP tables and access methods.
