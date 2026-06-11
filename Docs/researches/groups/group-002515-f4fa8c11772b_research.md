## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_ptp.c`
- Purpose: Precision Time Protocol support for `igb` MAC variants. It exposes a PHC via `ptp_clock_register`, converts NIC `SYSTIM` values into kernel timestamps, configures RX/TX packet timestamping, and manages SDP pins for external timestamp/perout features.
- Important symbols/config: `IGB_SYSTIM_OVERFLOW_PERIOD` schedules periodic `timecounter` refresh for narrow hardware clocks; `IGB_PTP_TX_TIMEOUT` guards stuck TX timestamps; `igb_ptp_read_82576/82580`, `igb_ptp_read_i210`, `igb_ptp_adjfine_*`, `igb_ptp_adjtime_*`, `igb_ptp_gettimex_*`, `igb_ptp_settime_*` are the per-MAC PHC backends; `igb_ptp_feature_enable_82580/i210` programs external timestamp and periodic output requests.
- Dependencies/integration role: tightly coupled to `struct igb_adapter`, e1000 register accessors (`rd32`/`wr32`), Linux PTP/timecounter APIs, SKB hw timestamp plumbing, and link-speed-specific latency compensation for `i210/i211`. `igb_ptp_reset()` replays configuration after device reset.
- Risks/study notes: behavior is highly MAC-type-specific; register read order matters because timestamp reads latch on the lowest register; overflow handling is essential on 40/45-bit clocks; TX/RX hang recovery clears latched timestamp registers to unblock future events; perout setup includes phase alignment logic based on current pin level.

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_xsk.c`
- Purpose: AF_XDP zero-copy support for `igb`, including XSK pool enable/disable, RX descriptor population from XDP buffers, zero-copy RX NAPI path, XDP execution, and XSK TX submission/wakeup.
- Important symbols/config: `igb_xsk_pool_setup()`, `igb_alloc_rx_buffers_zc()`, `igb_clean_rx_irq_zc()`, `igb_xmit_zc()`, and `igb_xsk_wakeup()` are the main entry points; `igb_realloc_rx_buffer_info()` switches ring bookkeeping between classic and zero-copy layouts.
- Dependencies/integration role: depends on `xsk_buff_pool`, XDP helpers (`bpf_prog_run_xdp`, `xdp_do_redirect`), ring reconfiguration helpers (`igb_configure_{tx,rx}_ring`), and PTP inline RX timestamp extraction via `igb_ptp_rx_pktstamp()`. Enable/disable flows temporarily stop the queue pair NAPI and clean/rebuild rings.
- Risks/study notes: ring mode transitions are invasive and only safe with XDP enabled; RX buffer ownership is subtle because buffers may be passed to SKBs, redirected, transmitted back, or freed; `need_wakeup` handling changes return semantics and backpressure; TX currently sets RS on every descriptor, called out as a performance FIXME.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/Makefile`
- Purpose: kernel build manifest for the virtual-function `igbvf` driver.
- Important symbols/config: `obj-$(CONFIG_IGBVF) += igbvf.o` gates the module on Kconfig; `igbvf-y := vf.o mbx.o ethtool.o netdev.o` defines the linked translation units.
- Dependencies/integration role: this is the composition point for the VF driver; no optional objects are listed here, so the feature surface is fixed to those four source files.
- Risks/study notes: build ordering is straightforward; any ABI-visible VF change must land in one of these four objects or shared headers.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/defines.h`
- Purpose: common VF-specific hardware/software constants for descriptor sizing, queue enable bits, status bits, error codes, and duplex/speed values.
- Important symbols/config: descriptor multiple requirements (`REQ_{TX,RX}_DESCRIPTOR_MULTIPLE`), RX/TX status/error bit masks, `E1000_CTRL_RST`, `E1000_STATUS_*`, `E1000_SRRCTL_*`, queue enable bits, and `E1000_VF_INIT_TIMEOUT`.
- Dependencies/integration role: consumed throughout `netdev.c`, `vf.c`, and `ethtool.c` to interpret descriptor writeback state and program queue/register fields.
- Risks/study notes: this header mixes protocol-facing values (speed/duplex) with hardware bitfields; several macros are used in arithmetic/alignment paths, so wrong values would corrupt ring programming or stats interpretation.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/ethtool.c`
- Purpose: ethtool implementation for the VF driver, covering link settings, stats, register dump, ring sizing, interrupt coalescing, diagnostics, WOL stubs, and driver info.
- Important symbols/config: `igbvf_gstrings_stats` maps exposed stat names to offsets inside `struct igbvf_adapter`; `igbvf_set_ringparam()` reallocates ring resources under `__IGBVF_RESETTING`; `igbvf_{get,set}_coalesce()` translate user microseconds into device ITR programming.
- Dependencies/integration role: reads device status through `er32`, calls queue/resource lifecycle helpers from `netdev.c`, and exposes VF stats that are maintained in `igbvf_update_stats()`.
- Risks/study notes: most mutating operations serialize on the adapter reset bit and may bring the interface down/up; EEPROM and pause/WOL settings are intentionally unsupported; stat export relies on raw struct offsets, so layout changes in `igbvf_adapter` matter.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/igbvf.h`
- Purpose: primary internal header for the VF driver. It defines adapter/ring/buffer structures, queue sizes, ITR constants, state bits, and cross-file function declarations.
- Important symbols/config: `struct igbvf_ring`, `struct igbvf_adapter`, `struct igbvf_buffer`, `enum igbvf_state_t`, queue/ring size bounds, RX thresholds, and feature flags like `IGBVF_FLAG_RX_CSUM_DISABLED`.
- Dependencies/integration role: bridges the Linux netdev side with the low-level `vf.h` hardware model. Almost every C file in `igbvf/` depends on these layouts and constants.
- Risks/study notes: structure layout is significant for cacheline placement (`tx_ring` aligned), ethtool stat offset tables, and resource lifecycle assumptions; only one TX and one RX ring appear to be actively used in the visible code despite some fields being written as arrays.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.c`
- Purpose: mailbox transport between VF and PF. It implements polling, posted read/write helpers, VF mailbox lock acquisition, bit-check helpers, and mailbox parameter initialization.
- Important symbols/config: `e1000_poll_for_msg()`, `e1000_poll_for_ack()`, `e1000_{read,write}_posted_mbx()`, `e1000_obtain_mbx_lock_vf()`, `e1000_{read,write}_mbx_vf()`, and `e1000_init_mbx_params_vf()`.
- Dependencies/integration role: uses register macros from `regs.h` and mailbox protocol definitions from `mbx.h`; installed through `hw->mbx.ops` and then used by VF control flows in `vf.c` and `netdev.c`.
- Risks/study notes: timeouts are stateful and once exhausted force later posted operations to fail until reset; mailbox status bits are read-to-clear, so `e1000_read_v2p_mailbox()` caches them in `hw->dev_spec.vf.v2p_mailbox` to avoid losing events; all direct mailbox read/write paths assert `hw->mbx_lock`.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/mbx.h`
- Purpose: mailbox register bits, message type encodings, timeout constants, and VF/PF command IDs for the VF driver.
- Important symbols/config: `E1000_V2PMAILBOX_*` ownership/status bits, `E1000_VT_MSGTYPE_{ACK,NACK,CTS}`, `E1000_VF_MBX_INIT_{TIMEOUT,DELAY}`, and VF commands like `E1000_VF_RESET`, `E1000_VF_SET_MAC_ADDR`, `E1000_VF_SET_VLAN`, `E1000_VF_SET_LPE`.
- Dependencies/integration role: shared by `mbx.c` and `vf.c` to encode control-plane requests to the PF and interpret PF responses.
- Risks/study notes: protocol is compact and bit-packed; `E1000_VT_MSGINFO_SHIFT` overloads bits 23:16 for subcommands/counts, so message constructors must preserve type bits carefully.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/netdev.c`
- Purpose: main VF network driver implementation: PCI probe/remove, open/close, ring allocation and cleanup, RX/TX data paths, interrupt setup, NAPI polling, watchdog/reset handling, VLAN/unicast/multicast programming, MTU changes, suspend/resume, and PCI error recovery.
- Important symbols/config: `igbvf_{open,close,up,down,reinit_locked}`, `igbvf_{setup,free}_{tx,rx}_resources`, `igbvf_clean_{rx,tx}_irq`, `igbvf_xmit_frame_ring_adv()`, `igbvf_reset()`, `igbvf_watchdog_task()`, and MSI-X helpers (`igbvf_request_msix`, `igbvf_configure_msix`).
- Dependencies/integration role: central integration unit tying Linux netdev/NAPI/PCI APIs to `vf.c` hardware ops and `mbx.c` mailbox transport. It programs queue registers from `regs.h`, interprets descriptor formats from `vf.h`, and installs ethtool ops from `ethtool.c`.
- Risks/study notes: many control paths rely on `__IGBVF_RESETTING` for serialization; TX and RX each use a single active queue/vector in visible code; receive path supports header split with page recycling, which complicates DMA/unmap ownership; link state is PF-mediated and watchdog-triggered resets flush stuck TX when link disappears.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/regs.h`
- Purpose: VF MMIO register offsets and register access macros.
- Important symbols/config: register addresses for control/status, interrupt registers, queue descriptor rings (`RDBAL/RDLEN/RXDCTL`, `TDBAL/TDLEN/TXDCTL`), stats counters, and mailbox regions; helper macros `er32`, `ew32`, `array_er32`, `array_ew32`, `e1e_flush`.
- Dependencies/integration role: foundational low-level interface used across the VF driver and mailbox code.
- Risks/study notes: queue register macros switch address layouts after queue 3; access macros assume a local `hw` pointer in scope, so misuse is easy outside the established style.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.c`
- Purpose: VF-side hardware operations table and PF-mediated control routines for MAC reset, init, link checking, MAC/VLAN/unicast programming, multicast updates, and max receive size requests.
- Important symbols/config: `e1000_init_function_pointers_vf()`, `e1000_reset_hw_vf()`, `e1000_check_for_link_vf()`, `e1000_update_mc_addr_list_vf()`, `e1000_set_vfta_vf()`, `e1000_rar_set_vf()`, `e1000_set_uc_addr_vf()`, `e1000_rlpml_set_vf()`.
- Dependencies/integration role: fills `hw->mac.ops` and `hw->mbx.ops.init_params`; almost all hardware state changes are actually mailbox requests to the PF rather than direct register programming.
- Risks/study notes: link status is indirect and can be stale; reset logic depends on PF cooperation and mailbox CTS/ACK/NACK semantics; multicast programming truncates to 30 hash entries per mailbox message with no visible batching continuation.

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.h`
- Purpose: VF hardware model header. It defines device IDs, descriptor formats, hardware op tables, MAC/MBX info structures, stats structures, and the `struct e1000_hw` representation used by the VF driver.
- Important symbols/config: `union e1000_adv_{rx,tx}_desc`, `struct e1000_adv_tx_context_desc`, `enum e1000_mac_type`, `struct e1000_mac_operations`, `struct e1000_mbx_operations`, `struct e1000_hw`, and hardware capability constants like `E1000_RAR_ENTRIES_VF`.
- Dependencies/integration role: shared contract for `netdev.c`, `vf.c`, `mbx.c`, and `regs.h`; it abstracts PF-mediated operations behind function pointers.
- Risks/study notes: descriptor layout definitions are ABI-critical for DMA ring access; mailbox lock lives inside `struct e1000_hw`, so code treats hardware control operations as synchronized around that object.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/Makefile`
- Purpose: build manifest for the `igc` driver.
- Important symbols/config: `obj-$(CONFIG_IGC) += igc.o`; object list includes core MAC/PHY/NVM/PTP/TSN/XDP pieces; `igc-$(CONFIG_IGC_LEDS) += igc_leds.o` adds optional LED support.
- Dependencies/integration role: shows `igc` is a larger split driver than `igbvf`, with explicit PTP, TSN, dump, and XDP components linked into one module.
- Risks/study notes: optional LED object implies code in `igc.h` must tolerate LED support being absent.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc.h`
- Purpose: primary internal header for the `igc` driver, defining adapter/ring/buffer/timestamp/filter structures, driver-wide constants, feature flags, and cross-file APIs.
- Important symbols/config: `struct igc_adapter`, `struct igc_ring`, `struct igc_tx_buffer`, `struct igc_tx_timestamp_request`, PTP/AF_XDP/TSN-related fields, queue/ring sizing constants, latency constants, and ring flag helpers like `IGC_RING_FLAG_AF_XDP_ZC`.
- Dependencies/integration role: central contract for all `igc` compilation units; integrates Linux netdev, XDP, PTP, traffic scheduling, and hardware-specific `igc_hw.h` abstractions.
- Risks/study notes: this header encodes a very large feature surface in one adapter struct; multiple locks protect different domains (`stats64_lock`, `ptp_tx_lock`, `tmreg_lock`, `qbv_tx_lock`, `nfc_rule_lock`, `ptm_lock`), so concurrent behavior is nontrivial; several inline helpers assume descriptor and RSS layouts from `igc_base.h`.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.c`
- Purpose: base hardware support for I225/I226-class devices: reset, invariant discovery, NVM sizing, PHY initialization, base MAC/PHY op tables, initial hardware setup, and FIFO/PHY power-management helpers.
- Important symbols/config: `igc_reset_hw_base()`, `igc_init_nvm_params_base()`, `igc_setup_copper_link_base()`, `igc_init_{mac,phy}_params_base()`, `igc_get_invariants_base()`, `igc_init_hw_base()`, `igc_rx_fifo_flush_base()`, and device ID classifiers `igc_is_device_id_i225/i226()`.
- Dependencies/integration role: uses lower-level helpers from `igc_i225.h`, `igc_mac.h`, and `igc_hw.h`; exports `igc_base_info` containing base MAC/PHY operations for later per-device specialization.
- Risks/study notes: reset flow intentionally tolerates auto-read timeout to allow blank/EEPROM-less devices to continue; PHY init forcibly resets before reading ID to recover from firmware leaving page select wrong; RX FIFO flush contains a manageability-specific workaround that temporarily disables all RX queues.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.h`
- Purpose: small shared base header for `igc` descriptor layouts, SRRCTL field encodings, and base helper declarations.
- Important symbols/config: `union igc_adv_{tx,rx}_desc`, `struct igc_adv_tx_context_desc`, timestamp-related TX descriptor bits (`IGC_ADVTXD_MAC_TSTAMP`, `*_REG_*`, `*_TIMER_*`), `IGC_RAR_ENTRIES`, and `IGC_SRRCTL_*` field macros.
- Dependencies/integration role: included by `igc.h` and base/data-path code to interpret DMA descriptor memory and compose SRRCTL register values.
- Risks/study notes: timestamp register/timer selector bits are packed into the same TX descriptor control space, so callers must combine them correctly; SRRCTL helpers encode buffer sizes in hardware units rather than bytes.
