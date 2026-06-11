## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.c`
- Purpose: variant-specific support for Intel `ixgbe` X550-family MAC/PHY combinations. The file wires per-SKU `mac_ops`/`phy_ops`/`eeprom_ops`/`link_ops` tables and implements reset, EEPROM/flash access, firmware mailbox PHY control, IOSF sideband register access, SFP/SGMII/KR/iXFI setup, LASI/overtemp handling, and anti-spoofing/MDD helpers.
- Important symbols/configuration: `ixgbe_get_invariants_X550_*` seed device invariants from X540 and adjust PHY power handling and `link.addr`; `ixgbe_identify_phy_x550em` and `ixgbe_identify_phy_fw` choose PHY type from `device_id` and firmware; `ixgbe_fw_phy_activity` is the core firmware mailbox RPC used by `ixgbe_get_phy_id_fw`, `ixgbe_setup_fw_link`, `ixgbe_reset_phy_fw`, and overtemp/shutdown paths; `ixgbe_read_iosf_sb_reg_x550*`/`ixgbe_write_iosf_sb_reg_x550*` encapsulate internal PHY sideband access; `ixgbe_setup_mac_link_*`, `ixgbe_setup_kr_speed_x550em`, `ixgbe_setup_sgmii*`, `ixgbe_setup_ixfi_x550em` drive internal/external link mode transitions; EEPROM handling is centered on `ixgbe_read_ee_hostif_*`, `ixgbe_calc_checksum_X550`, `ixgbe_validate_eeprom_checksum_X550`, and `ixgbe_update_eeprom_checksum_X550`; public hooks include `ixgbe_set_fw_drv_ver_x550`, source-address pruning, ethertype anti-spoofing, and MDD helpers.
- Dependencies: heavily depends on shared ixgbe core abstractions from `ixgbe_x540.h`, `ixgbe_type.h`, `ixgbe_common.h`, `ixgbe_mbx.h`, and `ixgbe_phy.h`; many functions are wrappers around shared helpers like `ixgbe_host_interface_command`, `ixgbe_read_i2c_*`, `ixgbe_identify_module_generic`, `ixgbe_reset_phy_generic`, and X540 semaphore/reset code. Integration happens through final `const struct ixgbe_info ..._info` descriptors that select the correct ops tables for each device family and firmware-managed variant.
- Risks: behavior is highly branchy on `device_id`, media type, `mac.type`, and `nw_mng_if_sel`; wrong semaphore/token path can break shared MDIO/I2C access; several functions intentionally return `-EOPNOTSUPP` or null out ops, so call sites must tolerate missing PHY register access; reset/link flows interleave firmware, hardware, and dual-port coordination, making race handling around CS4227 reset and PHY token ownership critical; EEPROM checksum code mixes streamed hostif reads with pointer-driven sections and is sensitive to bounds.
- Study notes: read this file by subsystem, not linearly: `info` tables at the bottom first, then reset/init (`ixgbe_reset_hw_X550em`, `ixgbe_init_phy_ops_X550em`), then link-mode setup groups, then firmware PHY mailbox helpers, then EEPROM logic. Track how each SKU swaps ops tables, because that is the real control plane.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_x550.h`
- Purpose: public declarations for X550-specific helpers exported from `ixgbe_x550.c`.
- Important symbols/configuration: exposes `ixgbe_mvals_x550em_a`, `ixgbe_set_fw_drv_ver_x550`, source-address pruning, ethertype anti-spoofing, and MDD control/recovery functions.
- Dependencies: includes `ixgbe_type.h` for `struct ixgbe_hw`, integer types, and `IXGBE_MVALS_IDX_LIMIT`.
- Integration role: lets the rest of the ixgbe driver reference X550-only ops without pulling in the large implementation file.
- Risks: minimal by itself; correctness depends on prototypes matching the implementation and on callers using X550-only helpers on appropriate hardware.
- Study notes: treat it as the narrow ABI surface for the X550 implementation file.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_xsk.c`
- Purpose: AF_XDP zero-copy support for the PF driver, covering pool enable/disable, XDP execution on zero-copy RX buffers, zero-copy RX/TX ring servicing, cleanup, and wakeup handling.
- Important symbols/configuration: `ixgbe_xsk_pool` gates queue/pool usage on both an attached XDP program and `af_xdp_zc_qps`; `ixgbe_xsk_pool_enable`/`disable` DMA-map or unmap the `xsk_buff_pool` and reconfigure queue state; `ixgbe_run_xdp_zc` executes the loaded XDP program and handles `PASS/TX/REDIRECT/DROP/ABORTED`; `ixgbe_alloc_rx_buffers_zc` posts XSK buffers into RX descriptors; `ixgbe_clean_rx_irq_zc` is the main zero-copy RX poll loop; `ixgbe_xmit_zc` and `ixgbe_clean_xdp_tx_irq` manage XSK TX descriptors and completion; `ixgbe_xsk_wakeup` rearms NAPI/interrupt processing.
- Dependencies: uses AF_XDP/XDP kernel APIs from `<net/xdp_sock_drv.h>` and `<net/xdp.h>`, plus ixgbe core ring helpers such as `ixgbe_txrx_ring_disable`, `ixgbe_determine_xdp_ring`, `ixgbe_xmit_xdp_ring`, and stats/update helpers from `ixgbe_txrx_common.h`.
- Integration role: plugs into queue lifecycle and NAPI paths so selected queues can switch from normal page-backed RX/TX handling to XSK buffer ownership with zero-copy semantics.
- Risks: descriptor/accounting logic is subtle around `next_to_use`/`next_to_clean`, discard handling for multi-buffer/non-EOP packets, and need-wakeup state transitions; `XDP_TX` uses optional locking via `ixgbe_xdp_locking_key`; failures in redirect or buffer allocation can leave queues in wakeup-required mode and reduce forward progress if not handled precisely.
- Study notes: focus on the ownership transitions of `bi->xdp` and on how `IXGBE_XDP_*` result codes feed the RX loop. The code is easier to understand if you trace one packet through `alloc_rx_buffers_zc -> clean_rx_irq_zc -> run_xdp_zc -> pass/tx/redirect cleanup`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/Makefile`
- Purpose: build rules for the `ixgbevf` virtual-function driver module.
- Important symbols/configuration: `obj-$(CONFIG_IXGBEVF) += ixgbevf.o`; base objects are `vf.o mbx.o ethtool.o ixgbevf_main.o`; `ipsec.o` is compiled only with `CONFIG_IXGBEVF_IPSEC`.
- Dependencies: driven by Kconfig symbols `CONFIG_IXGBEVF` and `CONFIG_IXGBEVF_IPSEC`.
- Integration role: defines the translation-unit composition of the VF module and makes IPsec offload an optional feature slice.
- Risks: feature skew is possible if headers assume IPsec support without respecting the config guards, but the visible code uses `#ifdef CONFIG_IXGBEVF_IPSEC` in `ixgbevf.h`.
- Study notes: this file is the quickest map of which sources are core versus optional.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/defines.h`
- Purpose: VF-local hardware constants and descriptor layouts for the `ixgbevf` driver.
- Important symbols/configuration: device IDs for 82599/X540/X550/X550EM/E610 VF variants; VF limits like `IXGBE_VF_MAX_TX_QUEUES`/`RX_QUEUES`; link-speed bits; queue/interrupt/register masks; advanced RX/TX descriptor status/error bit definitions; descriptor unions `ixgbe_adv_tx_desc` and `ixgbe_adv_rx_desc`; context descriptor struct `ixgbe_adv_tx_context_desc`; ITR/error-code constants.
- Dependencies: assumes common kernel integer/bit macros and is consumed by the VF driver sources for register programming and descriptor parsing.
- Integration role: this is the low-level ABI contract between driver code and the VF hardware/MMIO descriptor format.
- Risks: duplicated macro names appear (`IXGBE_RXDCTL_ENABLE`, `IXGBE_TXDCTL_ENABLE`) and must stay numerically consistent; any mismatch here directly corrupts RX/TX parsing or register programming; descriptor field endianness is explicit and easy to misuse.
- Study notes: keep this file open when reading RX/TX hot paths, ethtool register tests, and IPsec descriptor decoding.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ethtool.c`
- Purpose: ethtool implementation for the VF driver: link settings, register dumps, ring sizing, coalescing, stats strings/data, RSS retrieval, diagnostics, and private flags.
- Important symbols/configuration: stats metadata is centralized in `struct ixgbe_stats` and `ixgbevf_gstrings_stats`; `ixgbevf_get_link_ksettings` reports only the current speed with autoneg disabled; `ixgbevf_get_regs` exposes 45 VF registers; `ixgbevf_set_ringparam` reallocates queue resources, including XDP rings, under `__IXGBEVF_RESETTING`; `ixgbevf_diag_test` supports offline link/register self-tests; `ixgbevf_get/set_coalesce` map ethtool usecs to EITR register format; RSS access uses mailbox-backed getters on older hardware and local cached tables on X550 VF and newer; private flag support currently exposes only `legacy-rx`.
- Dependencies: depends on `ixgbevf.h` for adapter/ring structure and resource management entry points, kernel ethtool API, and mailbox helpers for RSS on older devices.
- Integration role: user-space control/inspection surface for the VF netdevice. Several handlers trigger full VF down/up or reset paths, so this file is operationally tied to resource lifecycle and mailbox synchronization.
- Risks: `set_ringparam` has a large realloc/swap path with multiple failure exits; stats string count depends on live queue counts and must match the data-population loops; register tests perform real MMIO writes and are only safe in the driver’s expected offline mode; RSS behavior differs by MAC generation.
- Study notes: the most important flow is `set_ringparam`, because it shows how queue resources are cloned, replaced, and recovered. For observability, pair `get_strings` with `get_ethtool_stats`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.c`
- Purpose: VF-side IPsec offload management layered on PF mailbox support, plus Tx/Rx data-path helpers for ESP/AH packets.
- Important symbols/configuration: `ixgbevf_ipsec_set_pf_sa` and `ixgbevf_ipsec_del_pf_sa` are the PF mailbox control path; `ixgbevf_ipsec_restore` replays software SA tables after reset; `ixgbevf_ipsec_find_empty_idx` and `ixgbevf_ipsec_find_rx_state` manage local SA storage and inbound lookup; `ixgbevf_ipsec_parse_proto_keys` only accepts `rfc4106(gcm(aes))` with `IXGBE_IPSEC_AUTH_BITS` authentication and up to 128-bit key plus 32-bit salt; `ixgbevf_ipsec_add_sa`/`del_sa` implement `xfrmdev_ops`; `ixgbevf_ipsec_tx` annotates TX context data and trailer length; `ixgbevf_ipsec_rx` decodes descriptor packet types and attaches `xfrm_state`/`xfrm_offload` to the skb; `ixgbevf_init_ipsec_offload` enables netdev features and allocates SA tables.
- Dependencies: integrates with kernel XFRM/IPsec APIs, crypto AEAD metadata, and the VF mailbox path exposed by the PF. It uses structures from `ipsec.h` and adapter fields from `ixgbevf.h`.
- Integration role: bridges Linux XFRM state management to PF-programmed hardware offload while keeping VF-local software tables for reset recovery and RX lookup.
- Risks: PF/VF contract is implicit in mailbox message layout and return semantics; inbound lookup uses RCU/hash tables and must stay synchronized with SA deletion; `offload_handle` encoding is split between RX and TX table bases; algorithm support is intentionally narrow and rejects many valid XFRM configurations.
- Study notes: read together with `ipsec.h`. The control plane is mailbox-driven; the data plane only consumes the stored SA metadata and descriptor packet-type bits.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ipsec.h`
- Purpose: data structures and constants for VF IPsec offload state.
- Important symbols/configuration: table sizing and handle partitioning via `IXGBE_IPSEC_MAX_SA_COUNT`, `IXGBE_IPSEC_BASE_RX_INDEX`, `IXGBE_IPSEC_BASE_TX_INDEX`; RX mode flags `IXGBE_RXMOD_*`; per-SA structs `rx_sa` and `tx_sa`; transmit helper `ixgbevf_ipsec_tx_data`; top-level `ixgbevf_ipsec` with RX/TX counts, SA tables, and `DECLARE_HASHTABLE(rx_sa_list, 10)`; PF mailbox payload struct `sa_mbx_msg`.
- Dependencies: relies on XFRM types, kernel hash lists, and is included by `ixgbevf.h`.
- Integration role: shared schema for both control-plane mailbox programming and data-plane RX/TX helper logic.
- Risks: `sa_mbx_msg` layout is effectively an ABI with the PF mailbox consumer; table sizes and base-index math must remain aligned with `ipsec.c`.
- Study notes: this header defines the software model of VF IPsec state; it is the easiest entry point before reading the implementation.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf.h`
- Purpose: primary internal header for the VF driver, defining queue/ring/adapter data structures, feature flags, helper macros, and cross-file function prototypes.
- Important symbols/configuration: `struct ixgbevf_tx_buffer`, `ixgbevf_rx_buffer`, `ixgbevf_ring`, `ixgbevf_q_vector`, and `ixgbevf_adapter` form the core runtime model; queue counts are capped by `IXGBE_VF_MAX_*`; buffer sizing helpers `ixgbevf_rx_bufsz`, `ixgbevf_rx_pg_order`, and ring-state bit helpers drive RX allocation behavior; XDP support is embedded via `xdp_prog`, `xdp_ring[]`, and `xdp_rxq_info`; adapter feature bits include PF-advertised IPsec and ESX mailbox support plus private `LEGACY_RX`; config-guarded IPsec prototypes/stubs hide the optional feature.
- Dependencies: pulls in kernel networking, DMA, timer, and XDP headers plus local `vf.h` and `ipsec.h`.
- Integration role: shared contract across all VF source files. It ties together hardware abstraction (`struct ixgbe_hw`), netdev state, queue resources, RSS storage, mailbox locking, service work, XDP, and optional IPsec.
- Risks: many hot-path invariants are encoded as bit flags and inline helpers rather than types; queue array sizes and `num_*_queues` must stay consistent with runtime allocation; the adapter struct is large and conditionally compiled around `CONFIG_XFRM`, so layout assumptions outside this file would be brittle.
- Study notes: start here before reading VF sources. The struct layouts explain most later code, especially how stats, XDP, IPsec, and resource-management functions interrelate.
