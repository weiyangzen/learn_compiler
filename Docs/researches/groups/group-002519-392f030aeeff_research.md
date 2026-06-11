## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.c`
- Purpose: shared ixgbe MAC/PHY/NVM support layer. It centralizes generic hardware bring-up, flow control, EEPROM/NVM access, address/VLAN/multicast programming, manageability commands, PCIe shutdown handling, thermal sensor reads, and link-speed helpers used across multiple MAC generations.
- Important symbols/configuration: `ixgbe_setup_fc_generic`, `ixgbe_fc_enable_generic`, `ixgbe_fc_autoneg*`, `ixgbe_start_hw_generic`, `ixgbe_init_hw_generic`, `ixgbe_stop_adapter_generic`, EEPROM paths (`ixgbe_*eeprom*`, `ixgbe_*eerd*`, `ixgbe_*eewr*`), SW/FW semaphores (`ixgbe_acquire_swfw_sync`, `ixgbe_release_swfw_sync`), address/VLAN tables (`ixgbe_set_rar_generic`, `ixgbe_set_vfta_generic`, `ixgbe_update_mc_addr_list_generic`), host interface commands (`ixgbe_host_interface_command`, `ixgbe_hic_unlocked`), multispeed fiber helpers, and the MAC-dependent constant table `ixgbe_mvals_8259X`.
- Dependencies: heavy use of `struct ixgbe_hw` ops tables (`hw->mac.ops`, `hw->phy.ops`, `hw->eeprom.ops`), register access macros from `ixgbe_common.h`, MDIO/I2C constants, PCI config helpers, Linux sleeps/delays, and netdev logging macros.
- Integration role: this is the core reusable implementation behind per-device frontends. Higher-level driver code can swap behavior through ops hooks while reusing the same generic register/NVM/link logic.
- Risks: many routines directly manipulate hardware state and depend on precise ordering, flushes, and delays; semaphore misuse can deadlock EEPROM/FW access; EEPROM page-size detection overwrites a scratch region by design; `ixgbe_set_vfta_generic` has subtle VT/VLVF/VLVFB consistency rules; link handling mixes device- and media-specific branches, so extending device IDs incorrectly can silently break FC autoneg or speed decoding.
- Study notes: trace the lifecycle through `reset_hw -> start_hw -> setup_fc -> init_rx_addrs`; group the file mentally into subsystems: flow control, EEPROM/NVM, address filters, PCIe reset/shutdown, manageability, thermals, and link helpers. The ops-table indirection is the key abstraction boundary.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.h`
- Purpose: public interface for the generic ixgbe support layer plus low-level MMIO helpers and debug/logging macros.
- Important symbols/configuration: function prototypes for generic init, link, EEPROM, DCB-adjacent buffer control, VMDq/VLAN, anti-spoofing, manageability, thermals, and fiber link helpers; failure sentinels like `IXGBE_FAILED_READ_*`; thermal sensor register constants; MMIO helpers `IXGBE_WRITE_REG`, `IXGBE_READ_REG`, `IXGBE_WRITE_FLUSH`; `ixgbe_removed()` null-MMIO guard.
- Dependencies: includes `ixgbe_type.h` and `ixgbe.h`; relies on Linux I/O accessors like `writel`; logging macros depend on `struct ixgbe_adapter` layout and netdev/dev logging APIs.
- Integration role: establishes the cross-file contract used by shared code, per-MAC code, and the rest of the driver. It also standardizes safe register access so callers do not touch `hw_addr` directly.
- Risks: macros like `hw_dbg` and `ixgbe_hw_to_netdev` assume `hw->back` points at an `ixgbe_adapter`; misuse outside that context would be unsafe. Inline write helpers silently no-op if the device is “removed”, which is protective but can mask logic errors during debugging.
- Study notes: this header is the map for `ixgbe_common.c`; the prototype list shows the expected generic services, while the MMIO/logging block shows the foundation every other source file builds on.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.c`
- Purpose: device-agnostic Data Center Bridging logic: credit calculation, config unpacking, UP-to-TC mapping helpers, and MAC-family dispatch to 82598 vs 82599+ hardware programming backends.
- Important symbols/configuration: `ixgbe_ieee_credits` for IEEE ETS credit derivation; `ixgbe_dcb_calculate_tc_credits` for CEE-style credits; unpack helpers (`ixgbe_dcb_unpack_*`); `ixgbe_dcb_get_tc_from_up`; hardware dispatchers `ixgbe_dcb_hw_config`, `ixgbe_dcb_hw_pfc_config`, `ixgbe_dcb_hw_ets`, `ixgbe_dcb_hw_ets_config`, `ixgbe_dcb_read_rtrup2tc`.
- Dependencies: `struct ixgbe_dcb_config` from `ixgbe_dcb.h`; per-generation config functions from `ixgbe_dcb_82598.h` and `ixgbe_dcb_82599.h`; `hw->mac.type` for dispatch.
- Integration role: translates netlink/admin-facing DCB policy into hardware-neutral arrays and then into device-specific register programming calls.
- Risks: credit math is integer-based and intentionally clamps tiny bandwidth shares; misconfigured percentages can collapse to minimum credit behavior. `ixgbe_dcb_get_tc_from_up` defaults to TC0 if no higher TC matches, which is reasonable but important when reading behavior from partial mappings.
- Study notes: understand the distinction between CEE config (`ixgbe_dcb_config`) and IEEE ETS (`struct ieee_ets`). This file is mostly transformation logic; actual registers live in the 82598/82599 companion files.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.h`
- Purpose: DCB data model and shared constants for the ixgbe driver.
- Important symbols/configuration: sizes (`MAX_TRAFFIC_CLASS`, `MAX_USER_PRIORITY`, `MAX_BW_GROUP`), error codes, `enum strict_prio_type`, `enum dcb_pfc_type`, core structs (`tc_bw_alloc`, `tc_configuration`, `ixgbe_dcb_config`), and credit constants such as `DCB_CREDIT_QUANTUM`, `MAX_CREDIT_REFILL`, `MINIMUM_CREDIT_FOR_TSO`.
- Dependencies: Linux `dcbnl.h` for IEEE types and DCB userspace/kernel interface constants; `ixgbe_type.h` for hardware context types.
- Integration role: shared schema linking DCB netlink handling, generic DCB logic, and per-generation register programming.
- Risks: the same `tc_configuration.path[2]` array is reused for TX and RX via `DCB_TX_CONFIG`/`DCB_RX_CONFIG`; callers must preserve that convention. Credit-related constants encode hardware limits, so any mismatch in future hardware support would need structural updates here first.
- Study notes: read this before `ixgbe_dcb.c`; it explains the meaning of “BWG”, “link_percent”, refill vs max credits, and why the code can support both grouped CEE bandwidth and IEEE ETS.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.c`
- Purpose: 82598-specific DCB register programming for RX/TX arbiters, PFC, and TC statistics.
- Important symbols/configuration: `ixgbe_dcb_config_rx_arbiter_82598`, `ixgbe_dcb_config_tx_desc_arbiter_82598`, `ixgbe_dcb_config_tx_data_arbiter_82598`, `ixgbe_dcb_config_pfc_82598`, `ixgbe_dcb_hw_config_82598`; register sequences touch `RUPPBMR`, `RMCS`, `RT2CR`, `DPMCS`, `TDTQ2TCCR`, `PDPMCS`, `TDPT2TCCR`, `FCTRL`, `FCRTL/H`, `FCTTV`, `RQSMR`, `TQSMR`.
- Dependencies: arrays computed by generic DCB code (`refill`, `max`, `bwg_id`, `prio_type`, `pfc_en`) and hardware watermarks from `hw->fc`.
- Integration role: backend implementation selected when `hw->mac.type == ixgbe_mac_82598EB`.
- Risks: this code enables/disables arbitration modes by directly rewriting control registers; ordering matters. PFC thresholds come straight from `hw->fc.low_water/high_water` without extra validation here, so callers must prevalidate.
- Study notes: 82598 uses distinct RX/TX arbiter register sets and an older PFC programming model than 82599+. Compare side-by-side with `ixgbe_dcb_82599.c` to understand generation differences.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.h`
- Purpose: 82598-specific DCB register bit definitions and function prototypes.
- Important symbols/configuration: arbiter control masks like `IXGBE_DPMCS_*`, `IXGBE_RT2CR_*`, `IXGBE_TDTQ2TCCR_*`, `IXGBE_TDPT2TCCR_*`, `IXGBE_PDPMCS_*`, packet-buffer size constants, and the 82598 DCB programming prototypes.
- Dependencies: used exclusively by 82598 DCB implementation and callers dispatching into it.
- Integration role: isolates older-generation register layout/bit encodings from the generic DCB layer.
- Risks: bitfield constants are hardware-specific and terse; using them against another MAC family would misprogram arbitration. The packet-buffer constants are definitions only here; actual sizing policy is elsewhere.
- Study notes: treat this as a register glossary for `ixgbe_dcb_82598.c`; most names mirror the registers touched there.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.c`
- Purpose: 82599/X540/X550-family DCB backend, including RX/TX arbiter programming, PFC setup, and TC statistics mapping.
- Important symbols/configuration: `ixgbe_dcb_config_rx_arbiter_82599`, `ixgbe_dcb_config_tx_desc_arbiter_82599`, `ixgbe_dcb_config_tx_data_arbiter_82599`, `ixgbe_dcb_config_pfc_82599`, `ixgbe_dcb_hw_config_82599`; explicit UP-to-TC programming via `RTRUP2TC`/`RTTUP2TC`; PFC uses `FCCFG`, `MFLCN`, `FCRTL_82599`, `FCRTH_82599`.
- Dependencies: generic DCB-computed arrays and `prio_tc` mapping; `hw->mac.type` branches slightly inside PFC logic for X540/X550 per-TC receive PFC support.
- Integration role: the main DCB backend for newer ixgbe MACs, selected by `ixgbe_dcb.c` and also used by DCB netlink workflows.
- Risks: queue statistics mapping is hard-coded to the hardware’s non-uniform TX queue distribution; if queue topology changes elsewhere, stats assumptions here would become stale. PFC enablement derives TC thresholds by scanning priority-to-TC assignments, so wrong `prio_tc` mappings can silently shift which TCs get lossless behavior.
- Study notes: this is the more feature-complete DCB backend. The split between descriptor-plane arbitration, packet-plane arbitration, and PFC thresholding is central to understanding how DCB is realized on newer hardware.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.h`
- Purpose: 82599+ DCB register/bit definitions and prototypes.
- Important symbols/configuration: control bits for `RTTDCS`, `RTRPCS`, `RTTPCS`, UP-to-TC shifts, arbiter credit-field shifts, `IXGBE_RTTPCS_ARBD_DCB`, and `IXGBE_SECTX_DCB`.
- Dependencies: consumed by `ixgbe_dcb_82599.c` and included by other DCB code for prototypes.
- Integration role: per-generation register contract for the newer DCB backend.
- Risks: some names encode policy assumptions, e.g. WSP/SP/DCB arbitration delay constants; readers need the `.c` file context to know when a disable-then-enable sequence is required.
- Study notes: use this as the decode table for `ixgbe_dcb_82599.c` register writes, especially the credit-field shifts and UP-to-TC packing.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_nl.c`
- Purpose: DCB netlink control plane for ixgbe, supporting both legacy CEE-style callbacks and IEEE 802.1Qaz ETS/PFC/app configuration through `dcbnl_rtnl_ops`.
- Important symbols/configuration: change bitmap flags `BIT_PFC`, `BIT_PG_RX`, `BIT_PG_TX`, `BIT_APP_UPCHG`; `ixgbe_copy_dcb_cfg`; state and capability callbacks; CEE path `ixgbe_dcbnl_set_all`; IEEE path `ixgbe_dcbnl_ieee_setets`, `ixgbe_dcbnl_ieee_setpfc`, `ixgbe_dcbnl_ieee_setapp`, `ixgbe_dcbnl_ieee_delapp`; published ops table `ixgbe_dcbnl_ops`.
- Dependencies: `struct ixgbe_adapter`, `ixgbe_setup_tc`, generic DCB helpers from `ixgbe_dcb.c`, per-generation hardware programming, Linux DCB core helpers like `dcb_getapp`, `dcb_ieee_setapp`, `dcb_ieee_getapp_mask`, plus optional FCoE and SR-IOV hooks visible through macros/includes.
- Integration role: bridges userspace DCB management into the driver’s runtime config, hardware reprogramming, and sometimes full device reset/reopen flows.
- Risks: many setters mutate `temp_dcb_cfg` first and rely on `setall`/IEEE apply paths later; partial configuration state is expected. `ixgbe_dcbnl_devreset` stops and reopens the netdev while holding a reset bit, so callers must tolerate disruptive reconfiguration. Several paths assume `adapter->ixgbe_ieee_ets` exists before PFC/apply operations.
- Study notes: separate the two modes: CEE uses `temp_dcb_cfg` plus `setall`, IEEE uses cached `ieee_ets`/`ieee_pfc` structs and applies immediately. The `dcbx_cap` mode gate is the first branch to inspect for behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_debugfs.c`
- Purpose: debugfs hooks for manual register access and triggering selected netdev operations on a live adapter.
- Important symbols/configuration: global debugfs root `ixgbe_dbg_root`; command buffers `ixgbe_dbg_reg_ops_buf` and `ixgbe_dbg_netdev_ops_buf`; debugfs file ops for `reg_ops` and `netdev_ops`; lifecycle entry points `ixgbe_dbg_init`, `ixgbe_dbg_exit`, `ixgbe_dbg_adapter_init`, `ixgbe_dbg_adapter_exit`.
- Dependencies: Linux `debugfs`, `simple_*_buffer` helpers, module ownership, `struct ixgbe_adapter`, and netdev ops. Register access uses the common MMIO helpers.
- Integration role: optional runtime inspection/control surface for developers and support engineers, created per adapter under a driver-wide debugfs root.
- Risks: `reg_ops` allows arbitrary MMIO reads/writes from userspace with only debugfs file permissions as a guard; misuse can corrupt device state. Commands are parsed by simple `strncmp`/`sscanf`, with minimal validation beyond buffer size and syntax.
- Study notes: this file is operational tooling, not datapath logic. It is useful for understanding how maintainers expect to poke the device at runtime and which actions were considered safe enough to expose.
