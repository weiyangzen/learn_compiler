## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-fh.h`
- Purpose: central register/descriptor map for the Flow Handler (FH/TFH/RFH) DMA engines, RX/TX queue memory layout, and packed on-wire/on-DMA structs (`iwl_tfd`, `iwl_tfh_tfd`, `iwl_rb_status`, byte-count entries).
- Important symbols: queue/register range constants (`FH_MEM_*`, `RFH_*`, `TFH_*`, `SCD`-adjacent TX/RX registers), queue helpers like `FH_MEM_CBBC_QUEUE()`, DMA helpers like `iwl_get_dma_hi_addr()`, queue sizing macros, and packed TB/TFD structs that define ABI with device DMA.
- Dependencies: uses `iwl_trans`/`mac_cfg` to branch on generation (`gen2`, `mq_rx_supported` elsewhere), Linux bit helpers, DMA address helpers, and RX queue constants such as `IWL_MAX_RX_HW_QUEUES`.
- Integration role: included by transport/IO code for register dumps, DMA setup, queue programming, buffer sizing, and layout correctness across pre-22000, 22000+, AX210/BZ/IMR variants.
- Risks/study notes: this header is hardware contract, so alignment/bitfield comments matter more than naming; many addresses are generation-specific and the inline queue selector warns only at runtime; duplicate-looking RX size macros encode subtly different device families and should be traced together with caller generation checks.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.c`
- Purpose: thin traced IO wrapper layer over transport read/write primitives, plus polling helpers, peripheral access helpers, FH/RFH register dumps, and NMI forcing/sync logic.
- Important symbols: `iwl_write{8,32,64}()`, `iwl_read32()`, `iwl_read/write_direct*()`, `iwl_read/write_prph*()`, polling helpers (`iwl_poll_bits_mask`, `iwl_poll_direct_bit`, `iwl_poll_prph_bit`), `iwl_force_nmi()`, `iwl_dump_fh()`, `iwl_trans_sync_nmi_with_addr()`.
- Dependencies: relies on `iwl_trans_*` accessors/locking, device-family enums, PRPH/FH register constants from `iwl-prph.h`/`iwl-fh.h`, and PCIe activation via `iwl_pcie_gen1_2_activate_nic()`.
- Integration role: shared service layer for higher-level code that needs safe register access, explicit NIC-access acquisition, or debug dumping without binding directly to PCIe internals.
- Risks/study notes: direct/prph helpers return sentinel values (`0x5a5a5a5a`) on failed NIC access, which callers must treat as hardware-failure-like; `iwl_write64()` is split into two 32-bit writes, so ordering/atomicity are device-defined rather than guaranteed here; debug dumps only print 32-bit reads even for some 64-bit RFH base registers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-io.h`
- Purpose: public IO helper declarations plus small inline wrappers for bit set/clear, UMAC peripheral offset handling, and polling.
- Important symbols: `iwl_set_bit()`, `iwl_clear_bit()`, `iwl_write_prph()`, `iwl_umac_prph()`, `iwl_read/write_umac_prph*()`, `iwl_poll_umac_prph_bit()`.
- Dependencies: `iwl-devtrace.h` for trace declarations and `iwl-trans.h` for transport types and low-level bit-mask setter.
- Integration role: normalizes access to memory-mapped registers vs periphery vs UMAC-shifted periphery across device families, so callers can express logical register accesses without open-coding offset math.
- Risks/study notes: UMAC offset is runtime-configured through `trans->mac_cfg->umac_prph_offset`; wrong choice between raw PRPH and UMAC PRPH will silently hit a different address space on AX200+ families.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-modparams.h`
- Purpose: declares global module-parameter state and helper policies derived from it for HT aggregation and A-MSDU RX sizing.
- Important symbols: `struct iwl_mod_params`, enums for power/11n/A-MSDU/U-APSD settings, `iwl_enable_rx_ampdu()`, `iwl_enable_tx_ampdu()`, `iwl_amsdu_size_to_rxb_size()`.
- Dependencies: global `iwlwifi_mod_params`, Linux `BIT()`, logging via `pr_err`, and `KBUILD_MODNAME`.
- Integration role: many capability builders consult this header to mask firmware/NVM capabilities with operator policy (`disable_11n`, `disable_11ax`, `disable_11be`, A-MSDU size choice, restart policy elsewhere).
- Risks/study notes: helpers mix “policy override” and “validated conversion”; unsupported `amsdu_size` falls back to 4K after logging, so bad configuration degrades silently rather than hard-failing.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.c`
- Purpose: parses NVM/MEI/FW-provided regulatory and capability data into runtime `iwl_nvm_data`, builds band/channel maps and HT/VHT/HE/EHT capability tables, loads external NVM files, and converts MCC responses into cfg80211 regdomains.
- Important symbols/config: channel tables (`iwl_nvm_channels`, `_ext`, `_uhb`), SKU/regulatory enums, `iwl_init_channel_map()`, `iwl_init_vht_hw_capab()`, `iwl_init_he_hw_capab()`, `iwl_reinit_cab()`, `iwl_parse_mei_nvm_data()`, `iwl_parse_nvm_data()`, `iwl_parse_nvm_mcc_info()`, `iwl_read_external_nvm()`, `iwl_get_nvm()`, plus `iwl_nvm_get_regdom_bw_flags()` exposed for KUnit.
- Dependencies: heavy coupling to cfg80211/mac80211 structs, firmware capability TLVs/API versions, module params, CSR/PRPH IO for MAC address and OTP reads, MEI NVM handoff, and multiple firmware command/response layouts.
- Integration role: this is the bridge from hardware/firmware/NVM encoding to Linux-visible capabilities and regulatory behavior; later association, scan, and queue sizing logic depend on the channel arrays and capability bits built here.
- Risks/study notes: many branches are generation- and API-version-sensitive (`nvm_type`, `uhb_supported`, response version v2/v4, family 8000 vs legacy, FIPS, reduced-cap SKU, slow PCIe); HE/EHT capability tables are cloned from static defaults then patched in-place, so audit mutation sites carefully; channel validity under LAR intentionally differs from non-LAR, meaning “present in sband” is not equivalent to “currently usable.”

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-parse.h`
- Purpose: public interface for NVM parsing, external NVM loading, MCC/regdomain parsing, and capability flag definitions used by parser/tests.
- Important symbols: `enum iwl_nvm_sbands_flags`, `struct iwl_reg_capa`, `enum iwl_nvm_channel_flags`, `struct iwl_nvm_section`, parser/getter prototypes, optional KUnit export for `iwl_nvm_get_regdom_bw_flags()`.
- Dependencies: cfg80211 types, `iwl-nvm-utils.h`, and MEI NVM definitions.
- Integration role: shared contract between transport/opmode/NVM-loading code and the parser implementation.
- Risks/study notes: channel-flag semantics are context-sensitive, especially comments noting differences when LAR is enabled; callers must own/freeze returned allocations (`iwl_nvm_data`, regdomain, NVM section buffers).

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.c`
- Purpose: smaller helpers for band/channel slicing and HT capability construction reused by the main NVM parser.
- Important symbols: `iwl_init_sband_channels()` and `iwl_init_ht_hw_capab()`.
- Dependencies: `iwl_nvm_data`, cfg80211/mac80211 HT caps, module params, transport configuration (`rx_with_siso_diversity`, `ht_params`).
- Integration role: isolates repeatable low-level capability assembly so `iwl-nvm-parse.c` can focus on source parsing and per-band orchestration.
- Risks/study notes: `iwl_init_sband_channels()` assumes channels are already ordered by band inside `data->channels`; HT capability logic folds together firmware/NVM capability, module policy, and RF chain count, so testing should vary all three axes.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-nvm-utils.h`
- Purpose: defines the runtime NVM/capability container and declares helper functions to populate band/channel/HT data.
- Important symbols: `struct iwl_nvm_data` with hardware MAC, calibration placeholders, SKU flags, radio config fields, LAR/VHT160 state, per-band `supported_band`, per-band iftype data cache, and flexible `channels[]`.
- Dependencies: cfg80211/mac80211 types and `iwl_trans`.
- Integration role: core data object passed from parsing to the rest of the driver; capability builders in `iwl-nvm-parse.c` mutate this structure in place.
- Risks/study notes: flexible-array allocation size must match channel-table variant chosen by parser; capability booleans are post-policy values, not raw NVM bits.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-op-mode.h`
- Purpose: defines the operational-mode abstraction between transport and firmware/mac80211-facing logic, including lifecycle callbacks and firmware error reporting interface.
- Important symbols: `enum iwl_fw_error_type`, `enum iwl_fw_error_context`, `struct iwl_fw_error_dump_mode`, `struct iwl_op_mode_ops`, `struct iwl_op_mode`, and inline dispatch helpers (`iwl_op_mode_*`).
- Dependencies: Linux networking/debugfs/NAPI types, debug TLV types, and transport uses this header for callback invocation.
- Integration role: formal boundary between transport and concrete opmodes; transport can start/stop, deliver RX, queue notifications, and report fatal errors without knowing opmode internals.
- Risks/study notes: callback sleeping rules vary per hook and are documented inline; `dump_error` callers must respect the `context` handshake, especially around resets/stops.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.c`
- Purpose: stores firmware-supplied PHY database sections, groups channel-specific calibration blobs, and re-sends them to runtime firmware via host commands.
- Important symbols: opaque `struct iwl_phy_db`, section type enum, `iwl_phy_db_init/free/set_section()`, channel-group mapping helpers (`channel_id_to_papd`, `channel_id_to_txp`), `iwl_send_phy_db_data()`.
- Dependencies: firmware RX packet layout (`iwl_calib_res_notif_phy_db`), host-command transport send path, and driver logging.
- Integration role: acts as staging cache between calibration notifications and later runtime-image initialization.
- Risks/study notes: channel-group allocation assumes firmware sends largest index first; `iwl_phy_db_set_section()` uses `GFP_ATOMIC`, so allocation failure paths matter; channel validation/table mapping is hardcoded for 2.4/5 GHz only in visible code.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.h`
- Purpose: minimal public API for PHY DB lifecycle, section ingestion, and replay.
- Important symbols: `iwl_phy_db_init()`, `iwl_phy_db_free()`, `iwl_phy_db_set_section()`, `iwl_send_phy_db_data()`.
- Dependencies: transport and opmode headers for types.
- Integration role: keeps PHY DB opaque outside its implementation; callers only manage handle and data flow.
- Risks/study notes: the ABI is intentionally narrow, so understanding actual section semantics requires the `.c` file and firmware packet definitions.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-prph.h`
- Purpose: large register map for peripheral/internal device address space, especially power management, scheduler, FIFO, debug, reset, OTP, and various device-family-specific control registers.
- Important symbols: `APMG_*`, `DEVICE_SET_NMI_*`, `UREG_*`, `SCD_*`, FIFO/debug monitor registers, WFPM/CNVI/CNVR IDs, reset/doorbell bits, top-level helper macros extracting hardware ID fields.
- Dependencies: Linux bitfield macros; consumed by transport/IO/scheduler/NVM code.
- Integration role: hardware register vocabulary shared across the driver; many runtime decisions in other files are direct register writes/reads using these constants.
- Risks/study notes: addresses span multiple internal blocks and family revisions in one header; comments distinguish shared vs PRPH vs indirect spaces, which is critical because the same numeric offset can mean different access paths.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-scd.h`
- Purpose: small scheduler-control helper layer for queue chaining, aggregation, FIFO activation, and per-queue register address calculations.
- Important symbols: `iwl_scd_txq_set_chain()`, `iwl_scd_txq_enable_agg()`, `iwl_scd_disable_agg()`, `iwl_scd_activate_fifos()`, `SCD_QUEUE_WRPTR()`, `SCD_QUEUE_RDPTR()`, `SCD_QUEUE_STATUS_BITS()`, `iwl_scd_txq_set_inactive()`.
- Dependencies: `iwl-io.h` PRPH write helpers and SCD register definitions from `iwl-prph.h`.
- Integration role: convenience interface for queue setup/teardown in transport or opmode code configuring TX queues.
- Risks/study notes: queue address helpers special-case `<20` vs higher queues and warn on overflow; `iwl_scd_disable_agg()` writes zero mask through `iwl_set_bits_prph()`, which is unusual and worth tracing if behavior seems odd.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.c`
- Purpose: common transport implementation above PCIe-specific backends: allocation, firmware lifecycle, host-command dispatch, TX/RX queue control, memory access, reset escalation, reprobe scheduling, and error/restart coordination with opmode.
- Important symbols: restart tracking structs/workers, `iwl_trans_send_cmd()`, `iwl_trans_start_hw/fw()`, `iwl_trans_stop_device()`, `iwl_trans_tx()/reclaim()`, TXQ alloc/enable/disable/wait helpers, NIC access wrappers, PNVM/reduce-power loaders, `iwl_trans_determine_restart_mode()`.
- Dependencies: opmode callbacks, module params (`fw_restart`), FH constants, PCIe transport backends (`iwl_trans_pcie_*`, gen1/gen2 helpers), firmware-image lookup, Linux workqueues and device reprobe.
- Integration role: central orchestrator for all non-opmode device control; it shields upper layers from PCIe transport details while still enforcing device-state rules.
- Risks/study notes: restart escalation is stateful per device name and time-based; many APIs hard-fail unless `state == IWL_TRANS_FW_ALIVE`; reset worker and stop path share a careful handshake via `STATUS_RESET_PENDING` and `restart.mode.context`, which is key for avoiding double dumps/resets.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-trans.h`
- Purpose: transport-layer contract and core shared types: RX/TX packet formats, host command structures, transport configuration/state, queue metadata, debug structures, reset scheduling helpers, and transport API declarations.
- Important symbols: `struct iwl_rx_packet`, `struct iwl_host_cmd`, `struct iwl_trans_config`, `struct iwl_trans`, `enum iwl_trans_status`, `enum iwl_trans_state`, `enum iwl_reset_mode`, inline helpers for RB sizing, reset scheduling (`iwl_trans_schedule_reset()`, `iwl_trans_fw_error()`), queue-enable wrappers, and capability checks like `iwl_trans_is_top_reset_supported()`.
- Dependencies: config/debug/firmware headers, opmode API, Linux DMA/page/skbuff APIs, and module-parameter enum `iwl_amsdu_size`.
- Integration role: canonical interface between transport implementation, opmodes, firmware command users, and queue/DMA code.
- Risks/study notes: many structures here are ABI-like between generic code and PCIe backend, not just declarations; state/status bits are heavily relied upon for correctness, so reset/error paths should be read with the inline helpers in mind, not only `.c` implementations.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.c`
- Purpose: generic utility helpers for TSO/A-MSDU segmentation and mathematically correct averaging of negative dBm values.
- Important symbols: `iwl_tx_tso_segment()`, `iwl_average_neg_dbm()`, internal `iwl_div_by_db()`.
- Dependencies: networking stack GSO helpers, 802.11 header helpers, IP/TCP header access, skbuff list manipulation, and exported symbol plumbing.
- Integration role: shared helper code for TX datapath packet preparation and RF/noise/statistics processing.
- Risks/study notes: `iwl_tx_tso_segment()` mutates `skb_shinfo()` fields temporarily and reconstructs QoS/IP details per segment; `iwl_average_neg_dbm()` intentionally works in pseudo-linear fixed-point space, so it is more numerically careful than a naive average and should be preserved as-is unless revalidated.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.h`
- Purpose: declarations for shared utility helpers plus a small IE-offset finder.
- Important symbols: `iwl_tx_tso_segment()` with `CONFIG_INET` stub fallback, `iwl_find_ie_offset()`, `iwl_average_neg_dbm()`.
- Dependencies: cfg80211, 802.11 management frame layout, and skbuff/netdev types.
- Integration role: lightweight include for consumers needing TX segmentation, beacon IE parsing, or signal averaging.
- Risks/study notes: the no-`CONFIG_INET` stub deliberately warns and returns `-1`; `iwl_find_ie_offset()` returns `0` on failure, which overlaps a valid frame-start offset in principle, so callers must understand that it is intended for beacon variable fields only.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/Makefile`
- Purpose: build recipe for the `iwlmei` auxiliary module.
- Important symbols/configuration: `obj-$(CONFIG_IWLMEI) += iwlmei.o`, object list (`main.o`, `net.o`, optional `trace.o` under `CONFIG_IWLWIFI_DEVICE_TRACING`), include path tweaks via `CFLAGS_trace.o` and `ccflags-y`.
- Dependencies: kernel Kbuild config symbols and source layout relative to parent `iwlwifi`.
- Integration role: packages MEI-side support as a separate module gated by config.
- Risks/study notes: `trace.o` gets an extra include path only for that object; `ccflags-y += -I $(src)/../` means MEI code directly includes parent driver headers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/internal.h`
- Purpose: private declarations for internal MEI datapath helpers.
- Important symbols: `iwl_mei_rx_filter()` and `iwl_mei_add_data_to_ring()`.
- Dependencies: Ethernet/netdevice types and `sap.h` filter definitions.
- Integration role: internal split between MEI source files for RX filtering and ring-buffer/data-recording behavior.
- Risks/study notes: only prototypes are visible, so semantics must be derived elsewhere; `rx_handler_result_t` implies direct hook into Linux RX handler path.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/iwl-mei.h`
- Purpose: public API and protocol-facing data structures for coordination between `iwlwifi` and the separate `iwlmei` module handling CSME/SAP interaction.
- Important symbols: extensive DOC blocks describing lifecycle/ownership model; `struct iwl_mei_nvm`, connection/collocation structs, cipher/auth enums, callback table `struct iwl_mei_ops`, and exported APIs such as `iwl_mei_get_nvm()`, `iwl_mei_get_ownership()`, register/unregister, netdev handoff, host association notifications, and power/MCC/RFKill updates.
- Dependencies: Ethernet/skbuff/802.11 Linux types and `CONFIG_IWLMEI`; the header also provides full static-inline stubs when MEI support is disabled.
- Integration role: formal cross-module contract allowing the Wi-Fi driver to obtain NVM and ownership from CSME, mirror association state, and share datapath packets with the management engine.
- Risks/study notes: ownership and RF-kill semantics are central and intentionally asymmetric; many APIs may sleep and must not be called from callbacks originating in `iwlmei`; the `struct iwl_mei_nvm` layout is explicitly coupled to SAP protocol layout, so field changes are ABI-sensitive.
