## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.c`
- PF-side SR-IOV control and VF mailbox service for Wangxun NICs. It enables/disables VFs, allocates PF-side VF state/macvlan bookkeeping, pushes link/configuration to VFs, and processes VF mailbox requests.
- Key paths: `__wx_enable_sriov`, `wx_pci_sriov_enable/disable/configure`, `wx_msg_task`, `wx_vf_reset_msg`, `wx_rcv_msg_from_vf`, plus helpers for VF MAC/VLAN/macvlan, xcast mode, link state, queue reporting, and Rx/Tx gating.
- Depends on `struct wx` state from `wx_type.h`, mailbox protocol/constants from `wx_mbx.h`, register macros from `wx_type.h`, and shared helpers such as `wx_add_mac_filter`, `wx_set_vfta`, `wx_set_rx_mode`, `pci_enable_sriov`.
- Risks/study notes: resource cleanup is split between `wx_disable_sriov` and `wx_sriov_clear_data`; `__wx_enable_sriov` can leak `vfinfo` if `wx_alloc_vf_macvlans` fails after allocation; mailbox handlers trust PF/VF sequencing heavily via `clear_to_send`; `wx_write_qde`’s clear path uses `reg &= qde << i` with `qde==0`, which looks suspicious because it zeroes the whole register rather than a single bit.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.h`
- Small PF SR-IOV public header exposing VF-enable bit packing and exported PF-side control entry points.
- Important macros: `WX_VF_ENABLE_CHECK`, `WX_VF_NUM_GET`, `WX_VF_ENABLE` encode VF index plus enable flag in one integer.
- Integration role: included by PF drivers such as `ngbe_main.c`, `txgbe_main.c`, and link/PHY code that needs to notify VFs of link state.
- Study note: this header is interface-only; actual mailbox protocol details live elsewhere (`wx_mbx.h`, `wx_sriov.c`).

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_type.h`
- Core shared hardware/driver type and register-definition header for PF and VF drivers. It defines register addresses, bitfields, descriptor layouts, ring/vector structures, VF state, adapter state, and inline MMIO helpers.
- Important symbols for this subset: `struct wx`, `struct vf_data_storage`, `struct vf_macvlans`, PF flag enums, `VMDQ_P`, `WX_VF_REG_OFFSET`, `WX_VF_IND_SHIFT`, VM/VLAN/mailbox-related register macros, and `wr32/rd32/wr32m`.
- Integration role: every visible source file depends on this header for ABI-like struct layout and hardware register encoding; it is effectively the shared contract between common lib code and chip-family drivers.
- Risks/study notes: `struct wx` is very broad and couples PF, VF, PTP, mailbox, rings, and interrupt state; changes here are high-impact. `VMDQ_P(p)` captures `wx` implicitly, so it only works in scopes with a `wx` variable. Register macros encode silicon-specific behavior that higher layers assume is stable.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.c`
- VF-side mailbox/hardware helper layer. It resets a VF, negotiates mailbox API, submits config requests to the PF, and derives VF link status from PF notifications or local VF status registers.
- Key routines: `wx_reset_hw_vf`, `wx_set_rar_vf`, `wx_update_mc_addr_list_vf`, `wx_set_vfta_vf`, `wx_negotiate_api_version`, `wx_get_queues_vf`, `wx_check_mac_link_vf`.
- Depends on VF register definitions from `wx_vf.h`, shared mailbox ops from `wx_mbx.h`, and PF protocol semantics implemented in `wx_sriov.c`.
- Risks/study notes: mailbox ACK/NACK handling is minimal and assumes PF protocol correctness; `wx_reset_hw_vf` preserves/restores `b4_addr` MSI-X state if present; link checking mixes mailbox-driven PF status with direct register polling, so PF/VF reset races are important.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.h`
- VF public register/API header for the shared VF support code.
- Important content: VF BAR register offsets (`WX_VX*`), queue/interrupt limits, helper macros for RX/TX descriptor control encoding, PF link message decoding (`WX_PFLINK_STATUS`, `WX_PFLINK_SPEED`), and exported VF helper prototypes.
- Integration role: consumed by `wx_vf.c`, `wx_vf_common.c`, `wx_vf_lib.c`, and chip-specific VF drivers such as `ngbevf_main.c`.
- Study note: the header is the VF-side hardware ABI; queue counts are capped here (`WX_VF_MAX_TX_QUEUES`, `WX_VF_MAX_RX_QUEUES`) and later validated in mailbox responses.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.c`
- Shared VF netdev lifecycle layer: suspend/resume/remove, reset/reinit flow, mailbox-based Rx mode programming, VF open/close, watchdog link maintenance, and MSI-X IRQ request.
- Key routines: `wxvf_open`, `wxvf_close`, `wx_reset_vf`, `wx_set_rx_mode_vf`, `wxvf_watchdog_update_link`, `wx_request_msix_irqs_vf`, `wxvf_init_service`.
- Depends on VF mailbox helpers (`wx_vf.c`), VF ring/interrupt configuration (`wx_vf_lib.c`), and common lib functions like `wx_setup_resources`, `wx_free_irq`, `wx_service_timer`.
- Risks/study notes: link-update/reset behavior is flag-driven (`WX_FLAG_NEED_UPDATE_LINK`, `WX_FLAG_NEED_DO_RESET`) and serialized with `reset_lock`; `wx_set_rx_mode_vf` duplicates xcast-mode selection logic but ultimately uses mailbox requests, so PF capability/API mismatch can silently reduce behavior.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.h`
- Public header for shared VF lifecycle operations.
- Exposes VF PM hooks, IRQ request, reset, Rx-mode/configure helpers, and netdev open/close entry points used by chip-specific VF drivers.
- Integration role: `ngbevf_main.c` binds directly to these helpers rather than reimplementing VF lifecycle code.
- Study note: this header intentionally keeps chip-specific variation small; most VF behavior is centralized in libwx.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.c`
- Shared VF ring and MSI-X configuration logic. It programs VF IVAR/EITR, RSS state, descriptor rings, and unicast filter propagation to the PF.
- Key routines: `wx_configure_msix_vf`, `wx_write_uc_addr_list_vf`, `wx_configure_tx_vf`, `wx_setup_vfmrqc_vf`, `wx_configure_rx_ring_vf`.
- Depends on VF register macros from `wx_vf.h`, ring state in `struct wx_ring`, PCIe capability helpers, and generic queue helpers like `wx_disable_rx_queue`, `wx_alloc_rx_buffers`.
- Risks/study notes: RSS seed/RETA are always regenerated on setup; RX ring config enables RSC and optional descriptor merge based on PF-advertised flags, so feature mismatches with silicon are worth checking. Error handling for UC address programming ignores per-address failures.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.h`
- Public header for shared VF configuration helpers.
- Exposes MSI-X, RSS, TX, and RX ring setup helpers plus UC list synchronization.
- Integration role: used by `wx_vf_common.c` and potentially chip-specific VF startup code.
- Study note: all functions are thin hardware-setup interfaces; policy sits in `wx_vf_common.c`.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/Makefile`
- Kbuild fragment for the NGBE PF driver.
- Builds one module/object `ngbe.o` from `ngbe_main.o`, `ngbe_hw.o`, `ngbe_mdio.o`, and `ngbe_ethtool.o`.
- Integration role: shows NGBE reuses common `libwx` code and adds only a small chip-family layer.
- Study note: SR-IOV/VF support is pulled in indirectly from `libwx`, not listed here.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.c`
- NGBE-specific ethtool bindings layered on common `wx_ethtool` helpers, mainly customizing ring-size reconfiguration.
- Key logic: `ngbe_set_ringparam` clamps/aligned descriptor counts, handles running vs stopped device, allocates temp rings, then tears down and rebuilds queues via `ngbe_down`, `wx_set_ring`, `wx_configure`, `ngbe_up`.
- Depends on generic ethtool callbacks from `wx_ethtool.h`, common ring helpers, and NGBE lifecycle functions in `ngbe_main.c`.
- Risks/study notes: live ring resize is reset-heavy and assumes `wx_set_ring` plus `wx_configure` can rebuild state cleanly; no chip-specific validation beyond generic limits.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.h`
- Minimal header exporting `ngbe_set_ethtool_ops`.
- Integration role: called from `ngbe_probe` to bind the device’s ethtool table.
- Study note: no NGBE-specific ethtool ABI beyond what `ngbe_ethtool.c` installs.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.c`
- NGBE hardware-reset and EEPROM-check helpers.
- Key routines: `ngbe_eeprom_chksum_hostif` uses host interface firmware command `NGBE_FW_EEPROM_CHECKSUM_CMD`; `ngbe_reset_hw` stops adapter, issues LAN reset for non-MDI MACs, resets misc/GPIO power, clears counters, reloads MAC addresses and RAR state.
- Depends on common host-interface and reset helpers in `wx_hw.h`/`libwx`, plus NGBE-specific register IDs from `ngbe_type.h`.
- Risks/study notes: `ngbe_reset_misc` toggles SFP module power through GPIO when `gpio_ctrl` is set, so reset has board-specific side effects. EEPROM validation is delegated to firmware response rather than local checksum computation.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.h`
- Public header for NGBE hardware helpers.
- Exposes EEPROM hostif checksum, SFP power control, and full hardware reset.
- Integration role: used by `ngbe_main.c` during probe/reset and by board-control paths.
- Study note: the narrow API suggests most hardware manipulation lives in shared libwx.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_main.c`
- Main PF driver for 1GbE NGBE devices: PCI probe/remove/PM, netdev ops, interrupt handling, queue/resource lifecycle, phylink integration, WoL, and SR-IOV hookup.
- Important symbols: `ngbe_probe`, `ngbe_open/close`, `ngbe_up/down`, `ngbe_setup_tc`, `ngbe_irq_enable`, `ngbe_request_msix_irqs`, `ngbe_service_task`, and PCI driver field `.sriov_configure = wx_pci_sriov_configure`.
- Depends heavily on `libwx` for generic queue, mailbox, PTP, ethtool, RSS, interrupt scheme, and SR-IOV support; chip-specific pieces are reset/PHY/interrupt masks from NGBE headers.
- Risks/study notes: interrupt topology changes when `WX_FLAG_IRQ_VECTOR_SHARED` is set for 7 VFs; shutdown/suspend paths reconfigure WoL registers directly; SR-IOV enable is exposed through PCI core but actual VF mailbox work is in libwx.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.c`
- NGBE PHY/phylink glue. It exposes Clause 22/45 MDIO access, sets up phylink, and maps PHY link callbacks into MAC register programming plus VF link notifications.
- Key routines: `ngbe_mdio_init`, `ngbe_mac_link_up`, `ngbe_mac_link_down`, `ngbe_phylink_init`, with special internal-register access for `em_mac_type_mdi`.
- Depends on `phylink`, common MDIO helpers from `wx_hw.h`, PTP reset helpers, and `wx_ping_all_vfs_with_link_status` for propagating PF link events to VFs.
- Risks/study notes: `ngbe_mac_config` is empty, so most link behavior is deferred to link-up/down transitions. Link-up code hardcodes TX config to `WX_MAC_TX_CFG_SPEED_1G` even though it also accepts 10/100 link speeds; that may be intentional MAC encoding but merits checking.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.h`
- Public header exporting NGBE MDIO/phylink initialization.
- Integration role: called from `ngbe_probe`.
- Study note: all PHY-specific runtime behavior is private to `ngbe_mdio.c`.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_type.h`
- NGBE chip-family constants: PCI IDs, subsystem IDs, register/mask definitions, queue/vector limits, EEPROM firmware command IDs, and driver-level capability constants.
- Important values: `NGBE_MAX_VFS_DRV_LIMIT` is 7, `NGBE_MAX_MSIX_VECTORS` is 9, queue defaults/maxima, and interrupt mask bits including `NGBE_PX_MISC_IC_VF_MBOX`.
- Integration role: informs PF probe, reset, MDIO, interrupts, ethtool sizing, and SR-IOV capacity.
- Study note: this file is the main NGBE-family configuration contract; many decisions in `ngbe_main.c` are simple translations of these constants into `struct wx`.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/Makefile`
- Kbuild fragment for the NGBE VF driver.
- Builds `ngbevf.o` from only `ngbevf_main.o`, relying on `libwx` for almost all VF behavior.
- Integration role: highlights the VF driver’s thin wrapper nature.
- Study note: no VF-specific hardware helper objects are needed beyond common libwx VF code.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_main.c`
- Main 1GbE VF driver: PCI probe/remove, minimal netdev ops, mailbox/VF reset during init, interrupt scheme init, and registration.
- Key routines: `ngbevf_sw_init`, `ngbevf_probe`, `ngbevf_set_num_queues`; netdev ops are mostly shared VF handlers (`wxvf_open`, `wxvf_close`, `wx_set_mac_vf`).
- Depends on `wx_vf.c`, `wx_vf_common.c`, common ethtool setup, and VF mailbox init/reset helpers.
- Risks/study notes: queue count is hard-fixed to 1 despite mailbox support for queue discovery; `ngbevf_sw_init` resets the VF before fully registering netdev, so probe depends on PF being alive and mailbox-responsive.

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_type.h`
- VF-family constants for NGBE virtual functions.
- Important values: VF PCI IDs, `NGBEVF_MAX_MSIX_VECTORS = 1`, single RX/TX queue, and small default descriptor counts.
- Integration role: constrains VF init in `ngbevf_main.c`.
- Study note: the single-vector/single-queue limit matches the thin VF implementation and simplifies shared VF code paths.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/Makefile`
- Kbuild fragment for the TXGBE PF driver.
- Builds `txgbe.o` from main, hardware, PHY, IRQ, FDIR, ethtool, and AML-specific files.
- Integration role: shows TXGBE has more chip-specific code than NGBE, especially for flow director and AML media handling.
- Study note: VF support still comes from `libwx`, not a separate txgbevf object in this subset.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.c`
- AML/AML40 media-management and phylink support, including GPIO module events, firmware host-interface module/EEPROM commands, and fixed-link phylink setup for high-speed parts.
- Key routines: `txgbe_gpio_init_aml`, `txgbe_gpio_irq_handler_aml`, `txgbe_identify_module`, `txgbe_set_phy_link`, `txgbe_setup_link`, `txgbe_phylink_init_aml`, and AML-specific phylink MAC callbacks.
- Depends on firmware mailbox/hostif support, GPIO registers from `wx_type.h`, SFP/QSFP parsing structures from `txgbe_type.h`, and shared VF link notification helpers.
- Risks/study notes: module detection is asynchronous via service flags; supported link modes are derived entirely from SFF identification bytes visible here, so unsupported/transitional modules will fail link config. `txgbe_read_eeprom_hostif` copies 4-byte chunks regardless of requested length rounding, so callers must size buffers carefully.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_aml.h`
- Public header for AML-specific GPIO, hostif, module, and phylink helpers.
- Integration role: used by TXGBE main, IRQ, and ethtool paths.
- Study note: this file marks the boundary between generic TXGBE logic and AML board/media specifics.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.c`
- TXGBE-specific ethtool layer. It extends common ethtool support with TXGBE link-mode reporting, flow-director rule management, module EEPROM reads, and ring resize.
- Key logic: `txgbe_get_link_ksettings`, `txgbe_set_ringparam`, `txgbe_get_rxnfc`/`txgbe_set_rxnfc`, and FDIR rule translation helpers between ethtool flow specs and internal ATR filters.
- Depends on `txgbe_fdir.c` for actual hardware programming, `txgbe_aml.c` for module EEPROM reads, and common `wx_ethtool` helpers for most generic ops.
- Risks/study notes: perfect filters support only one global mask per port; rule actions can target queues or drop; live ring resize omits explicit `wx_configure` after `txgbe_down` because `txgbe_up` internally calls it.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.h`
- Public header exporting TXGBE ethtool hookup and a TXGBE-specific link-ksettings helper.
- Integration role: `txgbe_main.c` installs the ethtool ops; other code can reuse `txgbe_get_link_ksettings`.
- Study note: public surface is intentionally small despite significant private ethtool logic.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.c`
- Flow Director implementation for TXGBE, covering signature hash computation, perfect-filter hashing/programming, filter mask setup, ATR sampling from outgoing TCP traffic, and filter restore/cleanup.
- Important symbols: `txgbe_atr_compute_perfect_hash`, `txgbe_atr`, `txgbe_fdir_set_input_mask`, `txgbe_fdir_write_perfect_filter`, `txgbe_configure_fdir`, plus the unrolled hash macros.
- Depends on TXGBE-specific register macros from `txgbe_type.h`, common packet-type decode/helpers from `libwx`, and `struct txgbe` filter lists/locks managed in `txgbe_main.c`.
- Risks/study notes: only one mask can exist for all perfect filters; IPv6 perfect-filter programming is explicitly incomplete despite some flow-type handling; ATR is TCP-only and samples on SYN or periodic packets, so filter learning is opportunistic rather than exhaustive.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.h`
- Public header for Flow Director/ATR entry points.
- Exposes perfect-hash generation, ATR sample hook, mask/filter programming, top-level FDIR configure, and cleanup.
- Integration role: wired into `struct wx` callbacks in `txgbe_sw_init` and used by ethtool rule management.
- Study note: this header is small because the real state lives in `struct txgbe` and `struct wx`.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.c`
- TXGBE hardware-reset, secure-TX-path, and EEPROM-check helpers.
- Key routines: `txgbe_disable_sec_tx_path`, `txgbe_enable_sec_tx_path`, `txgbe_validate_eeprom_checksum`, `txgbe_reset_hw`; reset includes flash-load wait, misc reset, counter clear, MAC address reload, and AML/SP-specific side effects.
- Depends on common EEPROM hostif readers, shared reset helpers, and TXGBE-specific register constants.
- Risks/study notes: EEPROM checksum calculation special-cases AML I2C pointer region by forcing words to `0xffff`; reset path toggles extra AML state (`TXGBE_PX_PF_BME`, `TXGBE_RDM_RSC_CTL_FREE_CTL`) for non-SP parts, so family-specific reset behavior diverges more than NGBE.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_hw.h`
- Public header for TXGBE hardware helper exports.
- Exposes secure-TX-path gating, EEPROM checksum validation, and full hardware reset.
- Integration role: used by main driver, AML helpers, and potentially PHY/control code.
- Study note: the secure-TX-path API is important because FDIR and link bring-up briefly gate protected datapaths.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.c`
- TXGBE interrupt plumbing. It separates queue MSI-X IRQs from a threaded miscellaneous IRQ domain that fans out link, GPIO/module, VF mailbox, and PTP events.
- Key routines: `txgbe_irq_enable`, `txgbe_request_queue_irqs`, `txgbe_setup_misc_irq`, `txgbe_misc_irq_handle`, `txgbe_misc_irq_thread_fn`, `txgbe_free_misc_irq`.
- Depends on `irqdomain`, common ISR helpers like `wx_msix_clean_rings`, mailbox task `wx_msg_task`, and AML GPIO interrupt handling.
- Risks/study notes: misc IRQ handling differs significantly between MSI-X and MSI/legacy. Nested IRQ-domain setup is nontrivial and failure cleanup spans multiple layers. VF mailbox handling is done in top-half for MSI-X before waking the thread.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.h`
- Public header for TXGBE interrupt helpers.
- Exposes queue IRQ request, misc IRQ setup/free, and interrupt enable control.
- Integration role: called from `txgbe_main.c` open/close and device bring-up paths.
- Study note: misc IRQ domain management stays private to the TXGBE family.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_main.c`
- Main PF driver for 10/25/40GbE TXGBE devices: PCI probe/remove, queue/resource lifecycle, phylink/media bring-up, PTP, FDIR, SR-IOV hookup, UDP tunnel offload registration, and service subtasks for module/link management.
- Important symbols: `txgbe_probe`, `txgbe_open/close`, `txgbe_up/down`, `txgbe_setup_tc`, `txgbe_do_reset`, `txgbe_service_task`, `txgbe_sw_init`, plus `.sriov_configure = wx_pci_sriov_configure`.
- Depends on extensive common libwx functionality and TXGBE-specific subsystems: IRQ domain code, AML module control, PHY init, FDIR, EEPROM validation, and media-type decoding.
- Risks/study notes: service work is flag-driven (`WX_FLAG_NEED_MODULE_RESET`, `WX_FLAG_NEED_LINK_CONFIG`) and central to AML link bring-up. Reset and close paths must coordinate PTP, phylink, FDIR, and SR-IOV state. Probe allocates `struct txgbe` only after hardware/EEPROM validation, so early failures leak less chip-private state than common state.
