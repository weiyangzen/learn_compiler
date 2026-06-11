## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.c`
- Purpose: PF-side mailbox transport for SR-IOV/VF communication. It exposes generic wrappers (`ixgbe_read_mbx`, `ixgbe_write_mbx`, `ixgbe_check_for_*`) over `hw->mbx.ops`, plus the default PF implementation in `mbx_ops_generic`.
- Important symbols: polling helpers `ixgbe_poll_for_msg`/`ixgbe_poll_for_ack`; posted operations `ixgbe_read_posted_mbx`/`ixgbe_write_posted_mbx`; PF/VF interrupt-bit handling via `ixgbe_check_for_bit_pf`; PF mailbox lock path `ixgbe_obtain_mbx_lock_pf`; concrete PF accessors `ixgbe_{read,write}_mbx_pf`; stats fields under `hw->mbx.stats`.
- Dependencies/config: hard-wired to MMIO register macros such as `IXGBE_PFMAILBOX`, `IXGBE_PFMBMEM`, `IXGBE_MBVFICR`, `IXGBE_VFLRE/C`; gated PF init by `CONFIG_PCI_IOV`; behavior varies by `hw->mac.type` in reset detection.
- Integration role: this is the low-level transport used by SR-IOV control flow in PF code. `mbx_ops_generic` is the dispatch table other code installs into `hw->mbx.ops`.
- Risks: polling loops busy-wait with `udelay`; timeouts return `-EIO` without finer diagnostics; `ixgbe_check_for_rst_pf` writes `IXGBE_VFLREC` even when reading `IXGBE_VFLRE` on 82599, so register-family correctness matters; mailbox locking is minimal and assumes register ownership bits are authoritative.
- Study notes: read this alongside the mailbox protocol constants in `ixgbe_mbx.h` and the VF message handler flow in `ixgbe_sriov.c`; the key mental model is “ops table + PF register implementation + optional posted wait”.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_mbx.h`
- Purpose: mailbox protocol/header file defining MMIO constants, PF/VF message IDs, API-version negotiation enums, feature bits, and the `ixgbe_mbx_operations` interface.
- Important symbols: `IXGBE_VFMAILBOX_SIZE`; PF mailbox bits (`IXGBE_PFMAILBOX_*`); interrupt cause masks (`IXGBE_MBVFICR_*`); message flags (`IXGBE_VT_MSGTYPE_ACK/NACK/CTS`, `IXGBE_VT_MSGINFO_*`); VF requests such as `IXGBE_VF_SET_MAC_ADDR`, `IXGBE_VF_GET_QUEUES`, `IXGBE_VF_FEATURES_NEGOTIATE`; `enum ixgbe_pfvf_api_rev`.
- Dependencies/config: includes only `linux/types.h`; PF init declaration is gated by `CONFIG_PCI_IOV`; exports `mbx_ops_generic` defined in `ixgbe_mbx.c`.
- Integration role: shared contract between mailbox transport and SR-IOV policy code. The message IDs here are decoded in `ixgbe_sriov.c`, and feature/version gates are enforced there.
- Risks: protocol evolution is append-only by comment for `enum ixgbe_pfvf_api_rev`; consumers must preserve numeric stability. Feature mask currently advertises only `IXGBEVF_PF_SUP_IPSEC` despite another defined bit.
- Study notes: this file is the protocol vocabulary; understanding `msgbuf[0]` layout (`type | ack/nack/cts | msginfo`) is essential before following VF request handling.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_model.h`
- Purpose: static tables and tiny helpers for programming flow-direct/match fields, apparently modeling packet-header offsets and next-header transitions for IPv4/TCP/UDP filters.
- Important symbols: `struct ixgbe_mat_field`, `struct ixgbe_jump_table`, `struct ixgbe_nexthdr`; field writers `ixgbe_mat_prgm_sip`, `ixgbe_mat_prgm_dip`, `ixgbe_mat_prgm_ports`; tables `ixgbe_ipv4_fields`, `ixgbe_tcp_fields`, `ixgbe_udp_fields`, `ixgbe_ipv4_jumps`; `IXGBE_MAX_HW_ENTRIES`.
- Dependencies/config: tied to `struct ixgbe_fdir_filter` and `union ixgbe_atr_input` from included driver headers; uses `__force __be32/__be16` casts to write network-order fields directly.
- Integration role: provides declarative match-programming metadata instead of open-coded header parsing logic. Other code can walk these tables to translate parsed offsets into ATR/FDIR input structures.
- Risks: tables are static data with sentinel `.val = NULL` / `.jump = NULL`; consumers must stop correctly. The forced-endian casts assume callers supply host values intended for wire-order storage.
- Study notes: this file is compact but table-driven; understand it as a schema for filter construction, not packet parsing itself.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.c`
- Purpose: bulk PHY/MDIO/I2C support for ixgbe, covering PHY discovery/reset, clause 22/45 register access, MDIO bus registration, copper link setup, SFP/QSFP module identification, EEPROM/I2C helpers, and bit-banged I2C primitives.
- Important symbols: combined I2C helpers `ixgbe_{read,write}_i2c_combined_generic_int`; PHY probe path `ixgbe_probe_phy`, `ixgbe_identify_phy_generic`, `ixgbe_get_phy_id`, `ixgbe_get_phy_type_from_id`; MDIO accessors `ixgbe_{read,write}_phy_reg_{mdi,generic}` and `ixgbe_mii_bus_*`; link setup paths `ixgbe_setup_phy_link_generic`, `ixgbe_setup_phy_link_tnx`, `ixgbe_setup_phy_link_speed_generic`; module detection `ixgbe_identify_{sfp,qsfp,module}_generic`; low-level I2C bit-banging functions `ixgbe_i2c_start/stop`, `ixgbe_clock_*`, `ixgbe_set/get_i2c_data`.
- Dependencies/config: depends heavily on `hw->phy.ops`, `hw->mac.ops`, EEPROM ops, MMIO register macros, Linux MDIO/mii infrastructure, `readx_poll_timeout`, PCI topology helpers, and per-MAC branching (`82599`, `X540`, `X550*`, `e610`).
- Integration role: this is the PHY abstraction layer that turns generic driver actions into MDIO/I2C transactions and hardware-specific policy. It also registers an external `mii_bus` for shared/internal PHY access.
- Risks: many flows are retry-based and return only `-EIO`/`-EBUSY`; semaphore misuse can deadlock access; bit-banged I2C timing is hardware-sensitive; module support policy is strict and can reject non-Intel optics unless overrides are enabled; `ixgbe_read_i2c_combined_generic_int` reads a checksum byte but does not validate it in this visible code.
- Study notes: split study into three layers: register access/semaphores, module-identification policy, and bus registration/topology quirks (`x550em_a` shared MDIO handling). The SFP/QSFP identification code is policy-heavy and worth reading independently from the transport helpers.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.h`
- Purpose: PHY/I2C header exporting EEPROM offsets, SFP/QSFP capability masks, vendor OUIs, timing constants, and prototypes for PHY and module-management routines.
- Important symbols: I2C device addresses `IXGBE_I2C_EEPROM_DEV_ADDR{,2}`; SFF offsets like `IXGBE_SFF_IDENTIFIER`, `IXGBE_SFF_QSFP_*`; cable/type masks (`IXGBE_SFF_DA_*`, `IXGBE_SFF_10GBASE*`, etc.); vendor OUIs; I2C timing constants; function prototypes for MDIO, I2C, module detection, and link setup.
- Dependencies/config: includes `ixgbe_type.h`; the prototypes match implementations in `ixgbe_phy.c`.
- Integration role: central constant map for interpreting optical module EEPROM contents and for driving PHY/I2C operations from the rest of the driver.
- Risks: many offsets and masks are protocol-spec-specific; misuse causes silent misidentification rather than compile errors. Timing constants are embedded policy for bit-banged I2C.
- Study notes: treat this as the reference sheet for `ixgbe_phy.c`; the SFF/QSFP offsets and capability bits explain most of the long module-identification branches there.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_ptp.c`
- Purpose: Precision Time Protocol support for ixgbe MAC variants, including PHC registration, cyclecounter/timecounter setup, hardware timestamp mode control, PPS/SDP output, overflow handling, and TX/RX timestamp retrieval.
- Important symbols: per-MAC timing constants (`IXGBE_INCVAL_*`, `IXGBE_X550_BASE_PERIOD`, `IXGBE_E610_BASE_PERIOD`); cyclecounter readers `ixgbe_ptp_read_82599` and `ixgbe_ptp_read_X550`; frequency adjustment paths `ixgbe_ptp_adjfine_82599` and `ixgbe_ptp_adjfine_X550`; timestamp-mode setup `ixgbe_ptp_set_timestamp_mode`; lifecycle functions `ixgbe_ptp_init`, `ixgbe_ptp_reset`, `ixgbe_ptp_suspend`, `ixgbe_ptp_stop`; hang detectors `ixgbe_ptp_rx_hang` and `ixgbe_ptp_tx_hang`.
- Dependencies/config: relies on Linux PTP core (`ptp_clock_*`, `timecounter`, `cyclecounter`), net timestamping config types, workqueues, and ixgbe MMIO registers; behavior is strongly split between 82599/X540 fixed-point counters and X550+/e610 “seconds/nanoseconds or cycles” format.
- Integration role: bridges NIC timestamp hardware into Linux PHC and packet timestamp APIs. It also manages hardware mode switches that affect packet receive/transmit classification and SDP-based PPS signaling.
- Risks: correctness depends on matching cyclecounter math to MAC family and link speed; some devices require periodic overflow reads; RX/TX hang recovery clears latched timestamps and may drop pending timestamp delivery; mode negotiation intentionally broadens some requested filters to what hardware can actually do.
- Study notes: the top file comments are essential: they explain why the driver uses different scaling models for older vs newer MACs. Follow the lifecycle as `create_clock -> start_cyclecounter -> init_systime -> hwtstamp mode`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.c`
- Purpose: PF-side SR-IOV management and VF control plane, including enabling/disabling SR-IOV, mailbox request handling, VF reset/reconfiguration, per-VF MAC/VLAN/link/bandwidth/spoofing controls, multicast programming, and MDD handling.
- Important symbols: SR-IOV bring-up `__ixgbe_enable_sriov`, `ixgbe_enable_sriov`, `ixgbe_disable_sriov`, `ixgbe_pci_sriov_configure`; mailbox processing `ixgbe_msg_task`, `ixgbe_rcv_msg_from_vf`, `ixgbe_vf_reset_msg`; VF config handlers `ixgbe_set_vf_{mac,vlan,lpe,macvlan}`, `ixgbe_get_vf_{queues,reta,rss_key,link_state}`, `ixgbe_update_vf_xcast_mode`, `ixgbe_negotiate_vf_api`, `ixgbe_negotiate_vf_features`; ndo entry points `ixgbe_ndo_set_vf_*`; rate limiting via `ixgbe_set_vf_rate_limit`.
- Dependencies/config: gated in part by `CONFIG_PCI_IOV`; depends on mailbox protocol from `ixgbe_mbx.h`, PF mailbox implementation, many ixgbe MAC ops (`set_vfta`, anti-spoofing, MDD hooks), PCI SR-IOV helpers, netdev APIs, and queue-pool geometry derived from `ring_feature[RING_F_VMDQ]`.
- Integration role: this is the policy layer above mailbox transport. It interprets VF requests, enforces PF-admin policy/trust, mutates hardware filter state, and wires into PCI SR-IOV configuration callbacks and ndo operations.
- Risks: state is spread across hardware registers and `vfinfo[]`; ordering bugs around reset/mailbox/queue re-enable are possible; many policy failures respond with NACK but keep the VF alive; bandwidth and jumbo-frame logic are device-specific and restrictive; `ixgbe_msg_task` processes all VFs under `vfs_lock`, so slow mailbox handling can serialize control-plane work.
- Study notes: study this in three slices: SR-IOV lifecycle, mailbox protocol dispatch, and admin ndo controls. The mailbox command switch directly reflects constants in `ixgbe_mbx.h`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.h`
- Purpose: SR-IOV public header exposing VF-count limits, PF helper prototypes, ndo control hooks, and a small inline helper for writing per-VF VLAN insertion state.
- Important symbols: VF caps `IXGBE_MAX_VFS_DRV_LIMIT`, `IXGBE_MAX_VFS_{1TC,4TC,8TC}`; prototypes for mailbox/MDD/VF control functions; inline `ixgbe_set_vmvir`.
- Dependencies/config: `ixgbe_restore_vf_multicasts` and `ixgbe_enable_sriov` are conditionally declared with `CONFIG_PCI_IOV`; `ixgbe_set_vmvir` writes `IXGBE_VMVIR`.
- Integration role: shared interface between SR-IOV implementation and the wider driver. The inline helper encapsulates the register encoding for VLAN ID + QoS + enable bit.
- Risks: VF limits encode hardware/resource policy, not just PCI maximums; callers must still validate traffic-class and pool constraints in implementation.
- Study notes: use this as the concise index for SR-IOV entry points; most semantics live in `ixgbe_sriov.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sysfs.c`
- Purpose: exposes thermal sensor data through Linux hwmon/sysfs for supported adapters.
- Important symbols: show callbacks `ixgbe_hwmon_show_{location,temp,cautionthresh,maxopthresh}`; attribute builder `ixgbe_add_hwmon_attr`; entry/exit hooks `ixgbe_sysfs_init` and `ixgbe_sysfs_exit`.
- Dependencies/config: depends on `adapter->hw.mac.ops.init_thermal_sensor_thresh` and `get_thermal_sensor_data`; uses devm-managed hwmon registration and a driver-owned `hwmon_buff`/`hwmon_attr` structure layout not shown here.
- Integration role: converts ixgbe thermal sensor state into standard hwmon files like `tempN_input`, `tempN_label`, `tempN_max`, `tempN_crit`.
- Risks: cleanup stub `ixgbe_sysfs_del_adapter` is empty, relying on devm for teardown; each show callback refreshes sensor data via MAC ops, so read cost depends on that implementation; absence of sensors silently disables the interface.
- Study notes: the file is small and mostly declarative. The key path is `init_thermal_sensor_thresh` populating `thermal_sensor_data`, then `ixgbe_add_hwmon_attr` mapping it to sysfs naming conventions.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_txrx_common.h`
- Purpose: shared TX/RX/XDP/AF_XDP function declarations and small constants for common datapath code.
- Important symbols: XDP result bits `IXGBE_XDP_*`; transmit command macro `IXGBE_TXD_CMD`; prototypes for RX cleanup and skb processing, XDP TX and redirect support, queue rearm, ring enable/disable, AF_XDP pool setup/wakeup, zero-copy RX cleanup, and per-ring stats updates.
- Dependencies/config: references `ixgbe_ring`, `ixgbe_q_vector`, `xdp_frame`, `xsk_buff_pool`, `net_device`, and advanced RX descriptor types defined elsewhere.
- Integration role: this header is the narrow interface between common datapath helpers and their implementations in source files not shown here. It groups classic skb path, XDP fast path, and AF_XDP zero-copy support.
- Risks: the XDP return flags are bitwise state, not a simple enum; callers must combine/test them correctly. `IXGBE_TXD_CMD` hard-codes `EOP|RS`, so users rely on additional per-packet flags elsewhere.
- Study notes: this file is an API surface, not logic. Use it to map the datapath subsystems present in the driver: standard RX/TX, XDP, zero-copy sockets, and queue control.
