## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ptp.c`
- Purpose: I225 PTP/PHC support for Intel `igc`, including clock read/write/adjust, hardware RX/TX timestamping, external timestamp and periodic output pins, PCIe PTM-based cross-timestamping, and suspend/reset handling.
- Important symbols: `igc_ptp_read`, `igc_ptp_adjfine_i225`, `igc_ptp_adjtime_i225`, `igc_ptp_gettimex64_i225`, `igc_ptp_feature_enable_i225`, `igc_ptp_set_timestamp_mode`, `igc_ptp_tx_hwtstamp`, `igc_ptp_init`, `igc_ptp_reset`. `adapter->ptp_caps` is populated with PHC callbacks; `adapter->tx_tstamp[]` models four TX timestamp registers.
- Configuration/register use: programs `IGC_SYSTIM*`, `IGC_TIMINCA`, `IGC_TIMADJ`, `IGC_TSAUXC`, `IGC_TSIM`, `IGC_TSYNCRXCTL`, `IGC_TSYNCTXCTL`, `IGC_TSSDP`, trigger/frequency output registers, and PTM registers `IGC_PTM_*`. Locking is split across `tmreg_lock`, `ptp_tx_lock`, `free_timer_lock`, and `ptm_lock`.
- Dependencies: Linux PTP core (`ptp_clock_info`, `ptp_clock_register`, `get_device_system_crosststamp`), kernel time APIs, PCI PTM helpers, SKB/XDP timestamp delivery (`skb_tstamp_tx`, `xsk_tx_metadata_complete`), and register macros from `igc_regs.h`.
- Integration role: bridges hardware timers and timestamp registers into netdev timestamping, socket/XDP completion paths, interrupt paths (`igc_ptp_tx_tstamp_event`), and device lifecycle (`init/suspend/stop/reset`).
- Risks: multiple hardware-specific workarounds imply fragile behavior, especially TX timestamp register 0 race handling and PTM polling; timeout/cleanup paths must correctly release SKB/XSK state; several paths assume `igc_i225` only.
- Study notes: the clearest entry points are `igc_ptp_init`, `igc_ptp_set_timestamp_mode`, `igc_ptp_tx_hwtstamp`, and `igc_ptp_reset`; follow how `adapter->tstamp_config`, `adapter->perout[]`, and `adapter->tx_tstamp[]` carry state across resets and interrupts.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_regs.h`
- Purpose: register map and MMIO access macros for the `igc` driver.
- Important symbols: register offsets for control/status, RX/TX rings, RSS/filtering, stats, TSN/PTP/PTM blocks, and MMIO helpers `wr32`, `rd32`, `wrfl`, `array_wr32`, `array_rd32`.
- Configuration role: defines the ABI between driver code and device registers, including timer/timestamp registers (`IGC_SYSTIM*`, `IGC_TXSTMP*`, `IGC_TS*`) and TSN registers (`IGC_TQAVCTRL`, `IGC_TXQCTL`, `IGC_STQT`, `IGC_ENDQT`).
- Dependencies: assumes a live `struct igc_hw *hw` in scope for the access macros; relies on `igc_rd32` implementation elsewhere.
- Integration role: central include consumed by `igc_ptp.c`, `igc_tsn.c`, and likely most other `igc` source; changes here affect all hardware programming.
- Risks: macro-based register IO is scope-sensitive and easy to misuse; wrong offsets or bit definitions would silently break multiple subsystems; `wr32` protects against removed hardware only via null-ish `hw_addr`.
- Study notes: use this as the decoding table while reading feature code; the PTP/PTM and TSN blocks are especially relevant for this subset.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.c`
- Purpose: TSN offload control for `igc`, covering frame preemption (FPE), launch time/taprio/Qbv, CBS/Qav, queue arbitration, and related buffer/register programming.
- Important symbols: `igc_fpe_init`, `igc_fpe_send_mpacket`, `igc_fpe_save_preempt_queue`, `igc_tsn_adjust_txtime_offset`, `igc_tsn_enable_offload`, `igc_tsn_disable_offload`, `igc_tsn_reset`, `igc_tsn_offload_apply`.
- Configuration/register use: programs `IGC_TQAVCTRL`, `IGC_TXQCTL`, `IGC_TXDCTL`, `IGC_STQT/ENDQT`, `IGC_QBVCYCLET*`, `IGC_BASET_*`, `IGC_GTXOFFSET`, `IGC_TXPBS`, `IGC_RXPBS`, `IGC_DTXMXPKTSZ`, and i226 retry-buffer control. FPE min fragment sizing is encoded through `IGC_TQAVCTRL_MIN_FRAG_MASK`.
- Dependencies: depends on adapter/ring state from `igc.h`, ETHTOOL MMSV APIs, TX descriptor helpers, PHC time registers (`IGC_SYSTIM*`), and queue metadata such as `launchtime_enable`, `cbs_enable`, `preemptible`.
- Integration role: converts user-configured TSN policies into hardware queue state; `igc_tsn_offload_apply` either applies directly or schedules a reset when TX mode must switch between legacy and TSN.
- Risks: heavy dependence on correct queue state and link speed; several features interact nontrivially (taprio, launch time, CBS, FPE); comments document silicon errata/workarounds, especially for i226 and future base time handling.
- Study notes: start with `igc_tsn_new_flags` and `igc_tsn_reset`, then inspect `igc_tsn_enable_offload` for the full programming sequence and per-queue policy mapping.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.h`
- Purpose: public TSN/FPE declarations and a few inline helpers for `igc`.
- Important symbols: `IGC_RX_MIN_FRAG_SIZE`, `SMD_FRAME_SIZE`, `enum igc_txd_popts_type`, `igc_fpe_is_pmac_enabled`, `igc_fpe_handle_mpacket`, `igc_fpe_transmitted_smd_v`.
- Dependencies: ETHTOOL MMSV event handling, RX/TX descriptor bit fields, and adapter FPE state.
- Integration role: lightweight interface between generic RX/TX paths and TSN/FPE logic; inline handlers classify special SMD verify/response frames and dispatch MMSV events.
- Risks: SMD detection assumes exact zeroed 60-byte frames; inline logic couples directly to descriptor encoding and event semantics.
- Study notes: useful as the contract layer for how normal packet paths recognize preemption control frames without pulling in the full TSN implementation.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.c`
- Purpose: XDP program attachment and AF_XDP zero-copy pool enable/disable for `igc`.
- Important symbols: `igc_xdp_set_prog`, `igc_xdp_enable_pool`, `igc_xdp_disable_pool`, `igc_xdp_setup_pool`.
- Configuration behavior: XDP program transitions may disable RX/TX rings and NAPI before swapping `adapter->xdp_prog`; pool setup DMA-maps the XSK pool and toggles `IGC_RING_FLAG_AF_XDP_ZC` on matching RX/TX rings.
- Dependencies: BPF/XDP core, AF_XDP pool APIs, driver ring control helpers (`igc_disable_rx_ring`, `igc_enable_tx_ring`, `igc_xsk_wakeup`), and netdev state.
- Integration role: small control-plane layer wiring XDP attach/detach and zero-copy queue provisioning into the broader `igc` queue lifecycle.
- Risks: enable/disable sequencing must stay consistent across paired RX/TX rings sharing one NAPI context; failure after DMA map or partial reset can leave queue state inconsistent if not carefully handled.
- Study notes: the key design choice is “reset queues only when XDP capability presence changes”; `need_update` and `needs_reset` are the state gates worth tracking.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.h`
- Purpose: minimal XDP interface for `igc`.
- Important symbols: prototypes for `igc_xdp_set_prog`, `igc_xdp_setup_pool`, and inline `igc_xdp_is_enabled`.
- Dependencies: `struct igc_adapter`, `struct bpf_prog`, `struct xsk_buff_pool`.
- Integration role: exposes the control hooks used by the rest of the driver and standardizes the simple “enabled iff `adapter->xdp_prog` is non-NULL” test.
- Risks: very thin wrapper, so semantic drift between this inline check and actual queue/ring state would be easy to introduce elsewhere.
- Study notes: mainly useful as the header boundary; most behavior lives in `igc_xdp.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/Makefile`
- Purpose: build manifest for the `ixgbe` driver and feature-conditioned subcomponents.
- Important symbols/configuration: `obj-$(CONFIG_IXGBE) += ixgbe.o`; main object list includes PTP, XSK, E610, devlink, firmware update, and regions; optional objects keyed off `CONFIG_IXGBE_DCB`, `CONFIG_IXGBE_HWMON`, `CONFIG_DEBUG_FS`, `CONFIG_FCOE`, `CONFIG_IXGBE_IPSEC`.
- Dependencies: Kbuild config symbols determine binary composition and feature surface.
- Integration role: shows devlink support is built from `devlink/devlink.o` and `devlink/region.o`, and that `ixgbe_ptp.o`/`ixgbe_xsk.o` are first-class parts of the module.
- Risks: feature combinations change exported behavior materially; build-time inclusion means some APIs in headers may only be valid under certain configs.
- Study notes: useful for scoping what “core” vs optional source is present in a given kernel configuration.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/devlink/devlink.c`
- Purpose: devlink support for `ixgbe`, centered on firmware version reporting, flash update exposure, and E610 firmware activation via EMP reset.
- Important symbols: `ixgbe_info_ctx`, `ixgbe_devlink_info_get`, `ixgbe_set_ctx_dev_caps`, `ixgbe_devlink_reload_empr_start`, `ixgbe_devlink_reload_empr_finish`, `ixgbe_allocate_devlink`, `ixgbe_devlink_register_port`.
- Configuration/data flow: builds running/stored version strings for DSN, board ID, OROM, ETRACK, FW API/build, NVM, netlist; only E610 gets the extended capability/pending-update path.
- Dependencies: devlink core APIs, firmware/NVM helper APIs (`ixgbe_discover_dev_caps`, inactive image version getters, EMP trigger, firmware refresh), PCI DSN, `ixgbe_adapter` devlink fields from `ixgbe.h`.
- Integration role: maps low-level firmware metadata into standardized devlink info/reload operations and creates the physical `devlink_port`.
- Risks: many operations degrade quietly when inactive-version reads fail by clearing pending flags; reload path depends on EMP reset availability and polling FWSM for readiness; behavior is strongly MAC-type-specific.
- Study notes: `ixgbe_devlink_info_get` is the main entry point; follow the E610 branches to understand new firmware-management support vs legacy reporting.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/devlink/devlink.h`
- Purpose: local devlink interface declarations for `ixgbe`.
- Important symbols: `ixgbe_allocate_devlink`, `ixgbe_devlink_register_port`, `ixgbe_devlink_init_regions`, `ixgbe_devlink_destroy_regions`.
- Dependencies: `struct ixgbe_adapter`, `struct device`.
- Integration role: keeps devlink support modular by separating allocation/port/region helpers from the rest of the driver.
- Risks: none in the header itself; correctness depends on callers respecting init/destroy ordering.
- Study notes: this is the narrow public surface for the two devlink implementation files in this subset.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/devlink/region.c`
- Purpose: devlink region support for E610 `ixgbe`, exposing flash NVM, shadow RAM, and device-capability snapshots/reads.
- Important symbols: `ixgbe_devlink_parse_region`, `ixgbe_devlink_nvm_snapshot`, `ixgbe_devlink_nvm_read`, `ixgbe_devlink_devcaps_snapshot`, `ixgbe_devlink_init_regions`, `ixgbe_devlink_destroy_regions`.
- Configuration/data flow: region names are `"nvm-flash"`, `"shadow-ram"`, and `"device-caps"`; NVM snapshot reads in 1 MiB chunks under repeated NVM semaphore acquisition to respect lock timeout limits.
- Dependencies: devlink region APIs, NVM lock/read helpers (`ixgbe_acquire_nvm`, `ixgbe_read_flat_nvm`, `ixgbe_release_nvm`), ACI capability listing for E610.
- Integration role: gives operator-facing binary access to firmware storage and firmware-reported capability blobs through devlink.
- Risks: partial snapshot failure must free large allocations; repeated lock/unlock per block is necessary but increases failure surface; region type dispatch is pointer-based against static ops objects.
- Study notes: good example of how the driver exposes raw firmware state safely-ish while keeping reads bounded and typed.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe.h`
- Purpose: central `ixgbe` driver header defining adapter/ring structures, feature flags, constants, helper macros, and major function prototypes.
- Important symbols: `struct ixgbe_adapter`, `struct ixgbe_ring`, `struct ixgbe_q_vector`, `enum ixgbe_tx_flags`, `enum ixgbe_state_t`, XDP/PTP/devlink fields, ring-state bit helpers, and feature flags `flags`/`flags2`.
- Configuration role: this header is the main internal ABI across `ixgbe` source files; it encodes queue sizing, descriptor math, build-time feature gates (`CONFIG_*`), and subsystem ownership fields.
- Dependencies: broad Linux networking, PCI, PHY, time/PTP, devlink, XDP, DCB, IPsec, and optionally FCoE/debugfs/hwmon APIs.
- Integration role: unifies classic data path, XDP, SR-IOV, devlink, firmware, and PTP within one adapter object; devlink region pointers and port state added here support the new E610 management code.
- Risks: very high coupling; small structural or flag changes can impact multiple subsystems; compile-time optional members and inline helpers can make behavior config-sensitive.
- Study notes: for this subset, focus on adapter fields referenced by devlink (`devlink`, `devlink_port`, `nvm_region`, firmware flags), PTP fields, and queue/ring layout used by data-path helpers.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_82598.c`
- Purpose: 82598-specific hardware operations for `ixgbe`, including link setup, reset, EEPROM/I2C access, VMDq/VLAN programming, flow control, and MAC/PHY op tables.
- Important symbols: `ixgbe_get_invariants_82598`, `ixgbe_init_phy_ops_82598`, `ixgbe_start_hw_82598`, `ixgbe_reset_hw_82598`, `ixgbe_fc_enable_82598`, `ixgbe_setup_mac_link_82598`, `ixgbe_check_mac_link_82598`, plus `mac_ops_82598`, `eeprom_ops_82598`, `phy_ops_82598`, `ixgbe_82598_info`.
- Configuration/register use: programs PCIe completion timeout, AUTOC-based link modes, VFTA/VMDq tables, Atlas analog registers, and RX/TX packet buffer sizes. Device ID and PHY type drive media/link behavior.
- Dependencies: shared generic helpers from common PHY/MAC/eeprom code, MDIO/I2C accessors, mailbox code, and constants from `ixgbe_type.h` via included headers.
- Integration role: supplies the board-specific function table consumed by the generic driver core for 82598 devices.
- Risks: many behaviors are conditioned on device ID, PHY type, and firmware/NVM contents; reset path includes double-reset logic and PHY init/reset branches that can fail in hardware-specific ways.
- Study notes: read top-down from invariants/init/reset into the op tables at the bottom; the op tables are the clearest summary of what 82598 overrides relative to generic code.

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_82599.c`
- Purpose: 82599-specific hardware support, including richer link/media handling, SFP/QSFP setup, AUTOC pipeline protection, Flow Director programming, firmware checks, reset, and op table wiring.
- Important symbols: `ixgbe_mng_enabled`, `ixgbe_init_mac_link_ops_82599`, `prot_autoc_read_82599`, `prot_autoc_write_82599`, `ixgbe_reset_pipeline_82599`, `ixgbe_reset_hw_82599`, `ixgbe_init_fdir_signature_82599`, `ixgbe_init_fdir_perfect_82599`, `ixgbe_fdir_*`, plus `mac_ops_82599`, `eeprom_ops_82599`, `phy_ops_82599`, `ixgbe_82599_info`.
- Configuration/register use: extensive `AUTOC/AUTOC2` manipulation for link mode, semaphore-protected LESM/FW interactions, ESDP-controlled laser and QSFP I2C arbitration, and Flow Director register programming including hash/mask/filter commands.
- Dependencies: shared generic code plus PHY, mailbox, EEPROM/I2C helpers, firmware/NVM contents, and multiple media-specific behaviors.
- Integration role: provides the board-override layer for 82599-family devices, especially around advanced link negotiation and hardware classifier setup.
- Risks: AUTOC handling is concurrency-sensitive and depends on firmware semaphore rules; reset and link-mode switching contain many special cases for multispeed fiber, WoL, management firmware, and LESM; Flow Director code has strict command completion assumptions.
- Study notes: two high-value areas are the AUTOC pipeline management path (`prot_autoc_*`, `ixgbe_reset_pipeline_82599`) and Flow Director programming path (`ixgbe_init_fdir_*`, `ixgbe_fdir_*`); both encode hardware-specific sequencing rules that the generic core relies on.
