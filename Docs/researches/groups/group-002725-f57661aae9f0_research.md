## `sources/bpf-next/drivers/net/wireless/ath/ath10k/rx_desc.h`
- Purpose: wire-format definitions for ath10k RX descriptors shared with firmware/hardware. It models attention, MPDU/MSDU/PPDU start/end records, fragmentation metadata, encryption types, and firmware RX descriptor flags.
- Important symbols: `enum rx_attention_flags`, `enum htt_rx_mpdu_encrypt_type`, `enum rx_msdu_decap_format`, many `RX_*_MASK/LSB/BIT` macros, and packed structs such as `rx_mpdu_start`, `rx_msdu_start{,_v1}`, `rx_msdu_end{,_v1}`, `rx_ppdu_start`, `rx_ppdu_end{,_v1}`.
- Configuration/versioning: there are parallel layout variants for older/v1 targets and WCN3990/QCA99x0/QCA9984/QCA6174/QCA988x. The unions show that the same logical descriptor differs per chip family.
- Dependencies: Linux endianness/types (`__le32`, `__packed`) and `BIT()` from `<linux/bitops.h>`. Consumers must use the mask/shift macros plus endian conversion; these structs are not CPU-native objects.
- Integration role: this header is the ABI contract for RX path parsing, checksum/offload interpretation, peer lookup, decapsulation mode, PHY/radar/locationing metadata, and firmware crash/debug data extraction.
- Risks/study notes: layout correctness is critical; every field is endian-sensitive and tightly packed. Comments contain the real semantic contract, including when fields are only valid on first/last MSDU/MPDU. Variant mismatch between chip families would silently corrupt parsing.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.c`
- Purpose: SDIO host-interface implementation for ath10k. It handles SDIO/MMC register access, mailbox RX/TX, BMI boot messaging, interrupt flow, async write queuing, sleep state management, crash dumping, probe/remove, and HIF ops wiring.
- Important symbols: low-level accessors `ath10k_sdio_{read,write,read32,write32,readsb,writesb32}`, mailbox RX pipeline `ath10k_sdio_mbox_rx_{alloc,fetch,fetch_bundle,process_packets}`, IRQ path `ath10k_sdio_mbox_proc_pending_irqs`, BMI exchange `ath10k_sdio_bmi_exchange_msg`, async write worker `ath10k_sdio_write_async_work`, HIF ops table `ath10k_sdio_hif_ops`, and crash path `ath10k_sdio_fw_crashed_dump`.
- Configuration/behavior: SDIO CCCR registers are explicitly programmed for drive strength, async IRQ mode, interrupt delay, and block size. Mailbox geometry is derived by `ath10k_sdio_set_mbox_info()` from device ID/chip revision. RX bundling is supported via HTC trailer/lookahead semantics.
- Dependencies: MMC/SDIO core APIs, ath10k core/HTC/HIF/BMI/WMI/mac/debug/coredump helpers, target register/host-interest constants from `targaddrs.h`, and state definitions from `sdio.h`.
- Integration role: this file is the full transport backend for SDIO chips, bridging ath10k core/HIF abstractions to mailbox-based firmware communication and lifecycle management.
- Risks/study notes: concurrency is non-trivial. The code mixes host-claimed SDIO transactions, mutex-protected IRQ shadow registers, spinlock-protected async queues, workqueues, timers, and NAPI. Error handling often starts recovery. Nested `sdio_claim_host()` interactions should be studied carefully because some helpers are called from contexts that already claimed the host.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/sdio.h`
- Purpose: SDIO transport constants, register definitions, mailbox geometry, queue sizing, and private driver state for `sdio.c`.
- Important symbols: mailbox size/address constants (`ATH10K_HIF_MBOX_*`), RX sizing limits (`ATH10K_SDIO_MAX_BUFFER_SIZE`, `ATH10K_SDIO_MAX_RX_MSGS`), sleep-control registers, `enum sdio_mbox_state`, and transport structs such as `ath10k_sdio`, `ath10k_sdio_bus_request`, `ath10k_sdio_rx_data`, and IRQ register shadows.
- Configuration: block size is fixed at 256 bytes; buffer maximum is 4096 bytes; there are two extended mailbox regions and a dummy gap; bus request pool size is 1024.
- Dependencies: HTC constants/types, SKB/list/workqueue/timer primitives, and Linux SDIO register macros reused through ath10k-specific masks for `FIELD_PREP/GET`.
- Integration role: central shared state for the SDIO backend, including mailbox addressing per endpoint, RX packet staging, async TX queueing, interrupt shadow copies, and power/sleep state.
- Risks/study notes: the comment on `ATH10K_SDIO_MAX_BUFFER_SIZE` explicitly says “Unsure of this constant”, which marks it as a likely maintenance hotspot. Queue sizing and packed IRQ register layout must stay aligned with firmware/HTC expectations.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.c`
- Purpose: SNOC transport backend for WCN3990-class devices. It defines copy-engine topology, service-to-pipe mapping, power/QMI bring-up, IRQ/NAPI processing, DMA-backed RX/TX handling, modem notifier behavior, firmware memory setup, and crash dumping.
- Important symbols: CE config tables `host_ce_config_wlan`, `target_ce_config_wlan`, service map `target_service_to_ce_map_wlan`, RX/TX callbacks like `ath10k_snoc_htc_rx_cb`/`ath10k_snoc_htt_tx_cb`, HIF ops `ath10k_snoc_hif_ops`, firmware indication entry `ath10k_snoc_fw_indication`, and probe/remove helpers.
- Configuration: this backend is hard-wired around `ATH10K_HW_WCN3990`, 35-bit DMA, 1 MiB MSA, 12 CE pipes, and explicit shadow register mappings. DT properties drive quirks, firmware-name override, XO calibration data, regulators/clocks, and reserved-memory selection.
- Dependencies: copy-engine layer (`ce.h`), QMI control path, power sequencing, regulators, clocks, IOMMU, reserved memory, remoteproc SSR notifier APIs, and ath10k core/coredump/debug/HTC/HIF.
- Integration role: this is the bus implementation for on-SoC Qualcomm SNOC devices. It owns transport resource setup, CE buffering, host/target CE agreement, firmware-side QMI enable/disable, and recovery signaling into the generic ath10k core.
- Risks/study notes: heavy platform coupling. Correctness depends on CE table coherence across host config, target config, and service map. There are multiple recovery-related flags (`CRASH_FLUSH`, `RECOVERY`, modem stopped) and different shutdown branches; mis-sequencing can leak IRQs, DMA mappings, or firmware state. `mapped_mem_size` in `ath10k_snoc::fw` is used in deinit but is not populated in this file, which is worth tracing.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.h`
- Purpose: private declarations for the SNOC backend.
- Important symbols: `struct ath10k_snoc_drv_priv`, `ath10k_snoc_pipe`, `ath10k_snoc_target_info`, `enum ath10k_snoc_flags`, and the main `struct ath10k_snoc` holding CE state, IRQs, power resources, firmware/IOMMU state, notifier, flags, and pending IRQ bitmap.
- Configuration: `CE_COUNT_MAX`-sized arrays are the structural backbone; flags capture registration, unregistering, modem state, recovery, and host-capability quirks.
- Dependencies: `hw.h`, `ce.h`, `qmi.h`, notifier and Linux device/power abstractions.
- Integration role: shared state container accessed by nearly every function in `snoc.c`, plus exported crash/fw-indication declarations.
- Risks/study notes: the struct mixes firmware mapping state, platform resources, transport state, and recovery flags, so lifecycle ordering matters. `use_tz` flips the firmware-loading strategy and should be tracked through probe/deinit paths.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.c`
- Purpose: spectral scan support, including FFT sample decoding from PHY error reports, debugfs control plane, and relayfs streaming of spectral samples to userspace.
- Important symbols: `ath10k_spectral_process_fft()`, `ath10k_spectral_scan_{config,trigger}()`, `ath10k_get_spectral_vdev()`, debugfs handlers for `spectral_scan_ctl`, `spectral_count`, `spectral_bins`, and relay callbacks `rfs_spec_scan_cb`.
- Configuration: spectral mode can be disabled/background/manual; FFT bin count is derived from `fft_size` and `WMI_SPECTRAL_BIN_SCALE_DEFAULT`. Bin length may be corrected by `ath10k_spectral_fix_bin_size()` using `hw_params.spectral_bin_discard`.
- Dependencies: ath10k core/debug/WMI ops, relayfs, debugfs, PHY error/FFT report definitions from visible includes, and per-vif state under `conf_mutex`.
- Integration role: converts firmware PHY FFT reports into `fft_sample_ath10k` TLVs for userspace tooling and exposes runtime spectral controls via debugfs.
- Risks/study notes: FFT decoding is heuristic in places. 80 MHz with 64 bins is explicitly rejected; “22/44/88 MHz” remapping is a documented empirical workaround, not a clean hardware spec mapping. Correct vif selection and mode reconfiguration depend on `conf_mutex`.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/spectral.h`
- Purpose: public spectral-scan interface and config types for ath10k.
- Important symbols: `struct ath10k_spec_scan`, `enum ath10k_spectral_mode`, and the feature-gated function declarations.
- Configuration: under `CONFIG_ATH10K_SPECTRAL`, real functions are exposed; otherwise no-op inline stubs keep callers simple.
- Dependencies: `spectral_common.h` and ath10k types referenced in function signatures.
- Integration role: isolates optional spectral support behind compile-time guards while keeping the rest of the driver buildable.
- Risks/study notes: stubbed-out behavior means callers must tolerate silent success with no spectral functionality when the config is disabled.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.c`
- Purpose: firmware code-swap support, allowing parts of firmware code to live in host memory to reduce target IRAM requirements.
- Important symbols: `ath10k_swap_code_seg_{alloc,fill,init,configure,release,free}()`. `fill()` parses a TLV-like swap blob and extracts a terminal BMI write address.
- Configuration: only one swap segment is supported despite arrays sized for a larger hardware format. Allocation is rounded to 2 bytes and capped by `ATH10K_SWAP_CODE_SEG_BIN_LEN_MAX`.
- Dependencies: ath10k core/BMI/debug, DMA coherent allocation, and swap blob/layout definitions from `swap.h`.
- Integration role: transforms a firmware-supplied code-swap binary into DMA-coherent host memory, then writes segment metadata to target memory during boot.
- Risks/study notes: parser trust boundary is here. It validates TLV lengths and magic trailer but ignores the per-item `address` field entirely. The comment in `release()` notes ownership cleanup is probably in the wrong layer, which is a maintenance smell.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/swap.h`
- Purpose: code-swap on-wire/in-memory format definitions and public entry points.
- Important symbols: blob size/magic constants, `ath10k_swap_code_seg_tlv`, `ath10k_swap_code_seg_tail`, `ath10k_swap_code_seg_hw_info`, `ath10k_swap_code_seg_info`, and the init/configure/release APIs.
- Configuration: hardware metadata supports up to 16 segment addresses, but software currently supports only 1 actual segment.
- Dependencies: endian types, DMA address type, and `struct ath10k_fw_file`.
- Integration role: ABI between firmware code-swap blobs, host parser/allocation logic, and BMI configuration writes.
- Risks/study notes: the split between `NUM_MAX` and `NUM_SUPPORTED` is easy to misuse. Hardware info is little-endian and must be written exactly as firmware expects.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/targaddrs.h`
- Purpose: target RAM addressing and host-interest structure definition shared between host and firmware.
- Important symbols: `struct host_interest`, `HI_ITEM(item)` offset macro, many `HI_OPTION_*`, `HI_RESET_FLAG_*`, `HI_ACS_FLAGS_*`, power-save/WOW/SMPS helpers, and board-data size constants per chipset.
- Configuration: `QCA988X_HOST_INTEREST_ADDRESS` and fixed field offsets are the core ABI. The comments emphasize that positions and fixed-size types must remain stable across firmware revisions.
- Dependencies: `hw.h` and generic offset/endian assumptions; this header is consumed by BMI/diagnostic/boot code rather than transport-specific logic only.
- Integration role: central boot/runtime coordination structure for firmware options, crash dump pointers, board data, UART/debug settings, SDIO features, power save, swap flags, and memory layout hints.
- Risks/study notes: this is effectively firmware ABI, not normal C struct evolution. Any field reordering or size change would break compatibility. Several subsystems in this manifest directly read `hi_acs_flags`, `hi_failure_state`, and `hi_option_flag2`.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.c`
- Purpose: nl80211 testmode support for starting/stopping UTF firmware, sending WMI/TLV test commands, and relaying UTF-originated events back to userspace.
- Important symbols: netlink policy `ath10k_tm_policy`, event handlers `ath10k_tm_event_{unsegmented,segmented}`, main command dispatcher `ath10k_tm_cmd()`, UTF lifecycle helpers `ath10k_tm_cmd_utf_{start,stop}`, firmware fetching helpers, and segmented TLV sender `ath10k_tm_cmd_tlv()`.
- Configuration: testmode command encoding is attribute-driven; TLV mode shares the same command value as GET_VERSION and is disambiguated by presence of `ATH10K_TM_ATTR_DATA`. UTF firmware loading tries API 2 naming first, then falls back to legacy `utf.bin`.
- Dependencies: cfg80211 testmode APIs, netlink, firmware loader, ath10k core/HIF/WMI/HW/debug, and optional code-swap initialization.
- Integration role: isolates factory/test firmware flows from normal runtime. It powers up the bus in `ATH10K_FIRMWARE_MODE_UTF`, starts core with alternate firmware components, and captures UTF WMI events before normal ath10k/mac80211 code sees them.
- Risks/study notes: state handling is delicate. UTF mode only works from `ATH10K_STATE_OFF`; event segmentation uses shared mutable fields (`expected_seq`, `data_pos`, `eventdata`) under `data_lock`; and failure paths must unwind firmware, power, and code-swap state consistently.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode.h`
- Purpose: public testmode interface with config-guarded declarations.
- Important symbols: `ath10k_testmode_destroy()`, `ath10k_tm_event_wmi()`, `ath10k_tm_cmd()`, plus no-op stubs when `CONFIG_NL80211_TESTMODE` is disabled.
- Configuration: compile-time feature gating keeps callers simple.
- Dependencies: `core.h`, SKB/mac80211 types in function signatures.
- Integration role: lets the broader driver call into testmode code without scattering `#ifdef`s.
- Risks/study notes: when disabled, commands return success-like no-ops in some cases (`ath10k_tm_cmd()` returns 0), so feature absence is silent at compile time.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/testmode_i.h`
- Purpose: internal UAPI-like constants for ath10k testmode.
- Important symbols: version constants, data-length limits, `enum ath10k_tm_attr`, and `enum ath10k_tm_cmd`.
- Configuration: `ATH10K_TM_CMD_TLV` intentionally aliases `ATH10K_TM_CMD_GET_VERSION`; callers must inspect attribute presence to distinguish them.
- Dependencies: none beyond standard macros.
- Integration role: shared contract between netlink parsing and userspace test tooling.
- Risks/study notes: the command alias is non-obvious and easy to mishandle in alternative parsers or documentation.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.c`
- Purpose: thermal throttling and temperature reporting integration using Linux thermal and hwmon frameworks.
- Important symbols: cooling-device callbacks, `ath10k_thermal_show_temp()`, `ath10k_thermal_event_temperature()`, `ath10k_thermal_set_throttling()`, and register/unregister helpers.
- Configuration: throttle state is a percentage capped at `ATH10K_THERMAL_THROTTLE_MAX`; quiet-mode period defaults to `ATH10K_QUIET_PERIOD_DEFAULT`; temperature is reported in millidegrees Celsius via hwmon.
- Dependencies: thermal framework, hwmon/sysfs, WMI ops (`pdev_get_temperature`, `pdev_set_quiet_mode`), ath10k core/debug locking and crash flags.
- Integration role: translates user/kernel thermal policy into firmware quiet-mode throttling and exposes firmware temperature reads through sysfs.
- Risks/study notes: temperature reads are synchronous WMI round-trips protected by `conf_mutex` and completion wait. Reads fail when firmware is off or in crash flush. Quiet-mode throttling only works when firmware advertises `WMI_SERVICE_THERM_THROT`.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.h`
- Purpose: thermal constants, state struct, and feature-gated declarations.
- Important symbols: timeout/default constants and `struct ath10k_thermal` with cooling device, completion, throttle state, quiet period, and latest temperature.
- Configuration: real APIs exist only when thermal support is reachable; otherwise inline stubs are provided.
- Dependencies: Linux thermal config macros and ath10k types.
- Integration role: shared storage embedded in `struct ath10k` and the public interface used by core/WMI event paths.
- Risks/study notes: the include guard is `_THERMAL_`, which is generic and could theoretically collide more easily than a project-specific macro.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/trace.c`
- Purpose: instantiate ath10k tracepoints and export the debug tracepoint symbol.
- Important symbols: `CREATE_TRACE_POINTS`, inclusion of `trace.h`, and `EXPORT_SYMBOL(__tracepoint_ath10k_log_dbg)`.
- Dependencies: Linux tracepoint/module/export infrastructure plus the tracepoint definitions in `trace.h`.
- Integration role: single compilation unit that materializes the trace events declared in the header.
- Risks/study notes: minimal logic; the main requirement is matching the `trace.h` declaration pattern exactly once in the build.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/trace.h`
- Purpose: ath10k tracepoint definitions for logs, WMI/HTT traffic, TX/RX frame pieces, diag containers, RX descriptors, and pktlog/debug payloads.
- Important symbols: helper `ath10k_frm_hdr_len()`, event classes `ath10k_log_event`, `ath10k_hdr_event`, `ath10k_payload_event`, and many `TRACE_EVENT`s such as `ath10k_wmi_cmd`, `ath10k_htt_rx_desc`, `ath10k_txrx_tx_unref`.
- Configuration: when `CONFIG_ATH10K_TRACING` is off, macros collapse to inline no-op trace functions. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set for local generation.
- Dependencies: Linux tracepoint machinery, `core.h`, and mac80211 header parsing via `ieee80211_hdrlen`.
- Integration role: provides structured instrumentation hooks across the driver without forcing runtime logging overhead when disabled.
- Risks/study notes: many events copy raw payloads into trace buffers, so payload sizes matter. `ath10k_frm_hdr_len()` intentionally clamps malformed frame headers to avoid out-of-bounds assumptions.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/txrx.c`
- Purpose: TX completion unref/status propagation and peer map/unmap bookkeeping for HTT-driven data path.
- Important symbols: `ath10k_txrx_tx_unref()`, peer lookup helpers `ath10k_peer_find()` / `ath10k_peer_find_by_id()`, wait helpers for peer creation/deletion, and HTT event handlers `ath10k_peer_map_event()` / `ath10k_peer_unmap_event()`.
- Dependencies: ath10k core/HTT/mac/debug, mac80211 TX status APIs, DMA mapping APIs, IDR for pending TX lookup, and waitqueue/spinlock primitives.
- Integration role: on TX completion it releases HTT bookkeeping, updates mac80211 status/ACK metadata/airtime, handles off-channel completion, and returns SKBs to the stack. Peer map handling tracks firmware peer IDs to software peer objects for later RX/TX operations.
- Risks/study notes: the TX completion path is synchronization-heavy and easy to get wrong: pending IDR removal under `htt->tx_lock`, data-lock protected offchannel completion, RCU usage for STA access, and different behavior for HL vs non-HL bus types. Peer map consistency depends on correct event ordering from firmware.

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/txrx.h`
- Purpose: declarations for TX completion and peer-map helpers.
- Important symbols: prototypes for `ath10k_txrx_tx_unref()`, peer find/wait helpers, and peer map/unmap event handlers.
- Dependencies: `htt.h` and ath10k types referenced in the signatures.
- Integration role: small interface boundary between HTT/core code and `txrx.c`.
- Risks/study notes: none in the header itself; semantics live in the implementation and especially in locking assumptions around peer lookup helpers.
