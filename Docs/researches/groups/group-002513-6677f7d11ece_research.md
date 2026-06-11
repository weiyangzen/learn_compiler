## `sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.c`
- Purpose: AF_XDP/XSK data-path glue for `idpf`, covering queue/pool association, XSK RX refill, XSK TX completion/transmit, pool setup, and user-triggered wakeups.
- Important symbols: `idpf_xsk_setup_queue()`/`idpf_xsk_clear_queue()` attach or detach `xsk_buff_pool` objects to RX, RX buffer, TX, and completion queues; `idpf_xskrq_poll()` is the XSK RX NAPI poll loop; `idpf_xsk_xmit()` and `idpf_xsksq_complete()` manage TX ring space, completion, and `xsk_tx_completed()`.
- Configuration/macros: queue feature bits such as `XSK`, `XDP`, `NOIRQ`, `GEN_CHK`, `HSPLIT_EN`; libeth macro generators (`LIBETH_XDP_DEFINE_*`, `LIBETH_XSK_DEFINE_*`) synthesize the XDP/XSK run/finalize/timer helpers around driver callbacks.
- Dependencies: Linux XSK APIs (`xsk_get_pool_from_qid`, `xsk_uses_need_wakeup`, `xsk_set_rx_need_wakeup`), libeth XDP/XSK helpers, `idpf` queue metadata, virtchnl2 split-queue descriptors, and driver XDP TX helpers from `xdp.h`.
- Integration role: only activates when `idpf_xdp_enabled(vport)` is true; maps netdev queue IDs to XSK pools, reconfigures queue behavior for zero-copy, and coordinates pool install/removal with `idpf_qp_switch()` when the netdevice is live.
- Risks/study notes: queue-to-pool mapping for buffer queues is discovered by scanning `vport->dflt_qv_rsrc` and assuming `splitq.rxq_sets[0]`; many setup failures are intentionally silent except pool setup/init paths; TX accounting (`pending`, `xdp_tx`, `next_to_clean/use`) is lock-sensitive and worth tracing alongside the libeth helpers.

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/xsk.h`
- Purpose: public interface for the `idpf` XSK/AF_XDP support layer.
- Important symbols: queue setup/clear (`idpf_xsk_setup_queue`, `idpf_xsk_clear_queue`), wakeup init (`idpf_xsk_init_wakeup`), buffer queue lifecycle (`idpf_xskfq_init`, `idpf_xskfq_rel`), TX cleanup/transmit (`idpf_xsksq_clean`, `idpf_xsk_xmit`), RX poll (`idpf_xskrq_poll`), pool setup/wakeup entry points.
- Dependencies: forward declarations keep the header narrow; consumers need `enum virtchnl2_queue_type`, `struct netdev_bpf`, and core `idpf` queue/vport types.
- Integration role: boundary between generic `idpf` code and the XSK-specific implementation in `xsk.c`.
- Risks/study notes: the header exposes only operational entry points, so most invariants live in `xsk.c`; review callers to see when queues are expected to be XSK-capable.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/Makefile`
- Purpose: kbuild manifest for the `igb` driver object.
- Important symbols/configuration: `obj-$(CONFIG_IGB) += igb.o`; the composite object is built from core MAC/NVM/PHY sources plus feature files such as `igb_ptp.o`, `igb_hwmon.o`, and `igb_xsk.o`.
- Dependencies: build is gated by kernel config `CONFIG_IGB`.
- Integration role: defines the compilation unit set for the Intel 82575/82576/82580/i350/i210/i211 shared driver.
- Risks/study notes: `igb_xsk.o` is always part of `igb-y` once `CONFIG_IGB` is on, so AF_XDP support is compiled into the driver rather than split by a secondary config here.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_82575.c`
- Purpose: main hardware-family implementation for 82575-derived MACs, including device identification, PHY/NVM/MAC op-table setup, reset/init, link setup, NVM checksum handling, SerDes/SGMII handling, EEE, mailbox-capable PF setup, and optional thermal support.
- Important symbols: `igb_get_invariants_82575()` classifies `device_id`, selects media mode, initializes MAC/NVM/PHY/mailbox ops; `igb_init_phy_params_82575()`, `igb_init_nvm_params_82575()`, and `igb_init_mac_params_82575()` populate function tables and feature flags; `igb_setup_copper_link_82575()` / `igb_setup_serdes_link_82575()` and `igb_check_for_link_82575()` form the link-management core.
- Configuration: behavior branches heavily on `hw->mac.type`, `hw->device_id`, media type, SGMII-vs-MDIO wiring, and NVM bits such as `NVM_COMPATIBILITY_BIT_MASK`, `NVM_WORD24_*`, and EEPROM link-mode/PCS settings.
- Dependencies: uses shared helpers from `e1000_mac.*`, `e1000_i210.*`, NVM/PHY read-write helpers, mailbox init for SR-IOV-capable devices, and many register/bit definitions from `e1000_defines.h`/`e1000_82575.h`.
- Integration role: this file is the family-specific backend plugged into `const struct e1000_info e1000_82575_info`; other driver code reaches this logic indirectly through the MAC/PHY/NVM op tables.
- Risks/study notes: many paths are hardware-errata-driven and stateful; SFP/SGMII media detection mutates `CTRL_EXT` and may fall back silently; semaphore and reset flows differ between pre-i210 and i210+; checksum update logic has per-port/per-family offsets and is a good place to trace before touching NVM behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_82575.h`
- Purpose: family-specific declarations and register/descriptor definitions for 82575-class hardware.
- Important symbols: exported helpers for SerDes power/link handling, PHY power-down, FIFO flush, and EEE/EMI/VMDq helpers; descriptor unions `e1000_adv_rx_desc`, `e1000_adv_tx_desc`, and `e1000_adv_tx_context_desc`; many queue, VMDq, DCA, and thermal constants.
- Dependencies: requires `struct e1000_hw` and common type/bit definitions from the shared headers.
- Integration role: provides the family-specific ABI used by `e1000_82575.c` and common MAC/driver code.
- Risks/study notes: this header mixes API surface and large hardware-definition blocks; when tracing behavior, separate exported functions from raw register constants to avoid conflating policy with encoding.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_defines.h`
- Purpose: shared register-bit, NVM, PHY, PCIe, flow-control, descriptor, and error-code definitions for the `igb` shared code.
- Important symbols: global error codes (`E1000_ERR_*`), link speeds/duplex constants, control/status bits (`E1000_CTRL_*`, `E1000_STATUS_*`), PHY/NVM offsets, flow-control advertisement bits, and many family-specific register encodings consumed throughout the driver.
- Dependencies: included broadly by `e1000_hw.h` and then effectively by most `igb` shared-code files.
- Integration role: central hardware vocabulary; almost every control path in the family sources maps policy decisions onto these constants.
- Risks/study notes: large surface area and some duplicated defines near the i210 flash section; any change here has wide blast radius, so call-site grep is essential before editing.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_hw.h`
- Purpose: shared hardware model for `igb`, defining device IDs, enums, op-table types, persistent hardware state structures, and the top-level `struct e1000_hw`.
- Important symbols: enums for MAC/media/NVM/PHY/bus types; `struct e1000_mac_operations`, `e1000_phy_operations`, `e1000_nvm_operations`, `e1000_mbx_operations`; `struct e1000_hw` with embedded MAC/PHY/NVM/FC/bus/mailbox state and the 82575-family `dev_spec` union.
- Dependencies: includes register/define headers plus `e1000_mac.h`, `e1000_phy.h`, `e1000_nvm.h`, and `e1000_mbx.h`; declares PCI config accessors that platform code must implement.
- Integration role: common contract between family-specific backend files and the higher-level `igb` driver logic.
- Risks/study notes: op tables are mutable at runtime during invariant/init phases, so behavior depends on initialization order; `dev_spec._82575` carries newer-family flags too, including i210 semaphore workaround state.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_i210.c`
- Purpose: i210/i211-specific extensions, mainly around NVM/flash/iNVM access, semaphore handling, XMDIO access, config-done polling, and a PLL erratum workaround.
- Important symbols: `igb_acquire_swfw_sync_i210()` / `igb_release_swfw_sync_i210()` implement i210-specific semaphore acquisition; `igb_init_nvm_params_i210()` switches between flash-backed NVM and OTP-backed iNVM; `igb_read_invm_i210()` exposes OTP-mapped words; `igb_update_nvm_checksum_i210()` writes checksum then commits to flash; `igb_pll_workaround_i210()` toggles PHY/power state to recover from bad PLL frequency after power-up.
- Configuration: branches on `igb_get_flash_presence_i210(hw)` and uses defaults for several NVM words on i211 when OTP lacks them.
- Dependencies: builds on generic semaphore helpers, 82580 PHY accessors, and shared register macros from `e1000_hw.h` / `e1000_i210.h`.
- Integration role: called from 82575-family init paths when `hw->mac.type` is `e1000_i210` or `e1000_i211`, overriding generic NVM behavior and SW/FW synchronization.
- Risks/study notes: semaphore logic intentionally force-clears once via `clear_semaphore_once`; write paths batch around `E1000_EERD_EEWR_MAX_COUNT`; iNVM exposure is sparse and returns defaults or reserved words for many offsets, so consumers must tolerate partial configuration data.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_i210.h`
- Purpose: public declarations and constants for i210/i211-specific helpers.
- Important symbols: prototypes for SW/FW sync, iNVM version reads, XMDIO access, NVM init, flash presence detection, PLL workaround, and config-done polling.
- Configuration: defines iNVM record parsing macros, version/image-field masks, LED defaults for copper/SerDes i210, i211 fallback NVM defaults, and PLL workaround constants.
- Dependencies: expects `struct e1000_hw` and `struct e1000_fw_version` from other shared headers.
- Integration role: consumed by common MAC code (`e1000_mac.h`) and the 82575 family backend.
- Risks/study notes: the macros here are tightly coupled to OTP record layout; use alongside `e1000_i210.c` to understand which offsets are truly supported.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_mac.c`
- Purpose: shared MAC-side utility layer for `igb`, handling bus discovery, VLAN/MTA/RAR programming, multicast hashing, flow control negotiation/application, LED control, semaphores, EEPROM auto-read checks, PCIe master disable, and manageability pass-through detection.
- Important symbols: `igb_setup_link()` orchestrates flow control defaults and delegates physical setup through `mac.ops.setup_physical_interface`; `igb_config_fc_after_link_up()` resolves IEEE pause negotiation for copper and SerDes; `igb_vfta_set()` manages VLAN filter and SR-IOV VLVF state; `igb_get_hw_semaphore()` / `igb_put_hw_semaphore()` are generic NVM/PHY lock primitives.
- Dependencies: relies on mutable op tables in `struct e1000_hw`, shared register definitions, PCI config readers, and driver-owned shadow arrays such as `adapter->shadow_vfta`.
- Integration role: family backends in `e1000_82575.c` wire these helpers into MAC/NVM/PHY operations; higher-level driver code uses them as shared behavior across multiple chips.
- Risks/study notes: several functions assume prior op-table initialization and valid `hw->back` adapter state; flow-control resolution is standards-driven but split across copper/SerDes branches; i210/i211 multicast programming includes a post-write verification loop for known hardware reliability issues.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_mac.h`
- Purpose: header for shared MAC helpers and manageability constants.
- Important symbols: declarations for link setup, flow-control helpers, RAR/MTA/VLAN programming, LED control, semaphore helpers, and `igb_enable_mng_pass_thru()`.
- Dependencies: includes `e1000_hw.h` plus PHY/NVM/define headers, and re-includes `e1000_i210.h` because some shared MAC paths call i210-specific helpers.
- Integration role: common API surface for both shared-code files and driver-facing family backends.
- Risks/study notes: this header is effectively the shared MAC service layer; most family files depend on it indirectly through op-table population or direct helper calls.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_mbx.c`
- Purpose: mailbox abstraction and PF-side mailbox implementation for VF communication.
- Important symbols: generic wrappers `igb_read_mbx()`, `igb_write_mbx()`, `igb_check_for_msg()/ack()/rst()`, plus polling helpers for posted operations; PF implementation includes `igb_write_mbx_pf()`, `igb_read_mbx_pf()`, lock helpers around `P2VMAILBOX`, and `igb_init_mbx_params_pf()`.
- Dependencies: uses `struct e1000_mbx_info` op table from `e1000_hw.h` and register definitions from `e1000_mbx.h`.
- Integration role: enabled for families where `igb_init_mbx_params_pf()` is called during invariant setup (visible here for 82576/i350 in `e1000_82575.c`), providing SR-IOV PF↔VF control messaging.
- Risks/study notes: polling timeouts zero out future posted-message ability until reset; PF mailbox locking is optimistic with bounded retries; mailbox stats are maintained in the shared `hw->mbx.stats` struct and can help trace VF control-path activity.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_mbx.h`
- Purpose: mailbox constants, message-type encodings, and public mailbox function declarations.
- Important symbols: `E1000_P2VMAILBOX_*` ownership/status bits, `E1000_MBVFICR_*` interrupt-cause masks, VF/PF message IDs (`E1000_VF_RESET`, `E1000_VF_SET_MAC_ADDR`, `E1000_PF_CONTROL_MSG`), and `E1000_VT_MSGTYPE_*` ACK/NACK/CTS bits.
- Dependencies: includes `e1000_hw.h` for the mailbox types.
- Integration role: protocol definition shared by mailbox implementation and VF/PF control-plane consumers.
- Risks/study notes: this header defines only the wire format and register protocol; message semantics beyond the IDs are implemented elsewhere, so treat it as transport/protocol scaffolding rather than policy.
