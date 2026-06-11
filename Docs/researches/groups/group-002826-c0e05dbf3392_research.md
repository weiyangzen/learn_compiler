## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/libertas_tf.h`
- Purpose: central ABI/header for the thinfirm `libertas_tf` driver. It defines firmware command IDs, radio/MAC constants, packed wire structs, driver-private state, and the command submission API shared across the implementation.
- Important symbols/config: `CMD_*` firmware opcodes, `CMD_RET()`, radio/preamble flags, region codes, `enum lbtf_mode`, `enum mv_ms_type`, buffer sizes like `LBS_UPLD_SIZE`, `MRVL_MAX_BCN_SIZE`, `MRVDRV_ETH_{TX,RX}_PACKET_BUFFER_SIZE`.
- Data layout is firmware-facing: `struct txpd`, `rxpd`, `cmd_header`, and all `cmd_ds_*` payloads are `__packed` and little-endian typed, so field order and sizes are ABI-sensitive.
- `struct lbtf_private` is the core runtime object: mac80211 handle, hardware ops, command queues, retry timer, multicast state, channel/rate tables, beacon PS queue, and tx/rx temporary skb state.
- Dependencies: Linux kernel locking/timer/workqueue primitives, mac80211 types, and a platform-specific `lbtf_ops` transport layer with `hw_host_to_card`, firmware programming, and reset hooks.
- Integration role: this header is the contract between the generic thinfirm logic and bus-specific code, and between driver code and the firmware command protocol.
- Risks/study notes: the `lbtf_cmd()` macro temporarily overwrites `hdr.size` to `sizeof(*cmd)` while preserving caller-provided copyback size via `__sz`; this is subtle and important for response handling. Any change to packed structs or endian annotations is firmware ABI breaking.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/main.c`
- Purpose: main mac80211-facing implementation for `libertas_tf`: device bring-up/teardown, workqueue-driven command and TX handling, RX path adaptation, and module init/exit.
- Important symbols/config: firmware version gate `LBTF_FW_VER_MIN/MAX`, module parameter `libertas_tf_debug`, static 2.4 GHz channel/rate tables, workqueue `lbtf_wq`, and mac80211 ops table `lbtf_ops`.
- Command flow: `lbtf_cmd_work()` processes pending firmware responses and retry-on-timeout logic; `command_timer_fn()` marks timeouts and requeues work. TX flow is asynchronous through `lbtf_op_tx()` and `lbtf_tx_work()`.
- Integration role: `lbtf_add_card()` allocates/registers `ieee80211_hw`, copies channel/rate capabilities into the wiphy, programs firmware, fetches HW spec, and registers with mac80211. `lbtf_rx()` translates firmware `rxpd` metadata into `ieee80211_rx_status`.
- Dependencies: heavy mac80211/cfg80211 integration, transport callbacks from `struct lbtf_ops`, and command helpers declared in the header.
- Risks: `lbtf_tx_work()` dereferences `priv->vif->type` before checking `priv->vif` is non-NULL, so queueing TX before interface setup would be unsafe. `lbtf_op_add_interface()` accepts AP/MESH, but `lbtf_add_card()` advertises only `STATION | ADHOC` in `interface_modes`; that visible mismatch is worth tracing. Retry logic requeues timed-out commands to the head of the pending list, which can starve later commands under repeated failures.
- Study notes: the RX padding fixup is subtle and tied to QoS/A4/A-MSDU framing rules; the TX path relies on the firmware-specific `txpd` prepended in skb headroom.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11ac.c`
- Purpose: 802.11ac/VHT support for `mwifiex`, mainly capability negotiation, TLV construction for firmware commands, BA defaults for 11ac, and center-frequency helpers.
- Important symbols/config: `max_rate_lgi_{80MHZ,160MHZ}` lookup tables, `mwifiex_fill_vht_cap_tlv()`, `mwifiex_cmd_append_11ac_tlv()`, `mwifiex_cmd_11ac_cfg()`, `mwifiex_set_11ac_ba_params()`, `mwifiex_is_bss_in_11ac_mode()`.
- Capability logic: VHT MCS maps from user config and AP response are intersected NSS-by-NSS, then converted to `rx_highest`/`tx_highest` using the static rate tables and channel-width support bits from `usr_dot_11ac_dev_cap_{a,bg}`.
- Integration role: used while composing association/join firmware buffers and while initializing aggregation defaults for VHT-capable links.
- Dependencies: adapter capability fields/macros from `decl.h`/`fw.h`, BSS descriptors carrying beacon VHT IEs, and cfg80211/mac80211 VHT struct definitions.
- Risks: the max-rate conversion assumes only the visible 80/160 MHz cases and falls back by decrementing MCS when lookup returns zero; correctness depends on the table encoding matching firmware/kernel expectations. `mwifiex_get_center_freq_index()` only covers selected 5 GHz channel groups and defaults to `42`, so uncommon regulatory/channel-width combinations need checking.
- Study notes: distinguish `BAND_A` from `BAND_AAC` usage; the file mixes capability selection and channel-width negotiation logic.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11ac.h`
- Purpose: small public header for 11ac/VHT support declarations and config bits.
- Important symbols/config: `VHT_CFG_{2GHZ,5GHZ}`, `enum vht_cfg_misc_config`, `DEFAULT_VHT_MCS_SET`, `DISABLE_VHT_MCS_SET`, `VHT_BW_80_160_80P80`.
- Integration role: declares the outward-facing helpers used by other `mwifiex` modules to build VHT TLVs and `HostCmd_CMD_11AC_CFG` commands.
- Dependencies: opaque `mwifiex_private`, `host_cmd_ds_command`, `mwifiex_11ac_vht_cfg`, and `ieee80211_vht_cap` definitions from other internal headers.
- Risks/study notes: mostly declarative, but the constants here are part of the driver’s internal configuration ABI; changes affect how callers build firmware commands.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11h.c`
- Purpose: 802.11h/DFS support for `mwifiex`: enabling firmware spectrum-management mode, appending join-time power/channel IEs, issuing CAC/radar commands, and surfacing DFS events to cfg80211.
- Important symbols/config: `mwifiex_init_11h_params()`, `mwifiex_11h_activate()`, `mwifiex_11h_process_join()`, CAC workqueue handlers, channel-report request builder, radar-detected handlers.
- Integration role: bridges firmware DFS/radar primitives with cfg80211 events like `NL80211_RADAR_CAC_FINISHED`, `...ABORTED`, `...DETECTED`, and channel switch notification.
- Dependencies: `mwifiex_send_cmd()`, BSS descriptors, wiphy band/channel tables, UAP config/start helpers, cfg80211 radar/CAC APIs, and firmware host command layouts.
- Risks: `mwifiex_11h_handle_chanrpt_ready()` iterates TLVs using a fixed pointer to `rpt_event->tlvbuf` each loop instead of advancing a local TLV cursor; that looks fragile and deserves verification against the real event buffer layout. DFS state is spread across delayed work, firmware state, and `wdev.links[0].cac_started`, so race review matters.
- Study notes: the join helper emits supported-channels as a passthrough TLV built from current kernel band data, not from firmware tables.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n.c`
- Purpose: core 802.11n/HT logic for `mwifiex`: HT capability filling, BA stream state management, firmware command builders for HT/AMSDU/tx-buffer config, join-time HT TLV construction, and AMPDU window tuning.
- Important symbols/config: `mwifiex_fill_cap_info()`, `mwifiex_cmd_append_11n_tlv()`, `mwifiex_send_addba()/send_delba()`, BA response handlers, `mwifiex_set_ba_params()`, `mwifiex_update_ampdu_txwinsize()`.
- Integration role: participates in association/join command composition, runtime BA negotiation, RA-list/WMM aggregation state, and adaptive AMPDU tuning across connected interfaces.
- Dependencies: cfg80211 HT capability data in `wiphy->bands`, firmware host command structs, WMM/RA-list helpers, station table lookups, and aggregation priority tables.
- Risks: `mwifiex_11n_delete_tx_ba_stream_tbl_entry()` has a suspicious guard `if (!tx_ba_tsr_tbl && mwifiex_is_tx_ba_stream_ptr_valid(...)) return;` which does not protect against invalid non-NULL pointers and likely intends `|| !valid`. That is a high-value review point. HT TLV construction assumes callers provide enough buffer space.
- Study notes: the file mixes protocol negotiation and runtime queue/BA bookkeeping; the BA tables and RA-list status transitions are the key state machine to map before changing behavior.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n.h`
- Purpose: public header for 11n/HT, BA, AMSDU/AMPDU, and reorder helpers.
- Important symbols/config: function prototypes for BA/reorder/TLV helpers plus inline policy helpers such as `mwifiex_is_ampdu_allowed()`, `mwifiex_is_amsdu_allowed()`, `mwifiex_space_avail_for_new_ba_stream()`, `mwifiex_find_stream_to_delete()`, `mwifiex_is_sta_11n_enabled()`.
- Integration role: centralizes 11n policy checks used by TX/WMM and station-management code, and pulls in the related aggregation/reorder subheaders.
- Dependencies: internal `mwifiex_*` state types, station table accessors, WMM RA-list structures, and 11n capability constants.
- Risks: prototypes include both `mwifiex_11n_get_rxreorder_tbl()` and `mwifiex_11n_get_rx_reorder_tbl()`; only the underscored form is implemented in the visible code, so the extra prototype looks like stale API surface. Inline helpers rely on shared mutable tables without local locking; callers must already hold appropriate locks or tolerate races.
- Study notes: this header encodes most of the policy-level rules for when aggregation is allowed, separate from the command-building logic.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.c`
- Purpose: TX-side A-MSDU aggregation implementation for 11n.
- Important symbols/config: `mwifiex_11n_form_amsdu_pkt()`, `mwifiex_11n_form_amsdu_txpd()`, and `mwifiex_11n_aggregate_pkt()`.
- Packet shaping: each source Ethernet skb is rewritten into an A-MSDU subframe with DA/SA, length, RFC1042 SNAP header, payload, and 4-byte alignment padding; the final aggregate gets a firmware `txpd` prepended with BSS, priority, and packet-type metadata.
- Integration role: consumes per-RA WMM queues, builds a DMA-aligned aggregate skb sized by `adapter->tx_buf_size`, and hands it to the transport `host_to_card()` path, including USB-vs-non-USB differences.
- Dependencies: WMM RA-list locking/state, skb helpers, transport interface ops, `mwifiex_write_data_complete()`, and power-save helpers for U-APSD.
- Risks: lock choreography is delicate; the function intentionally releases `ra_list_spinlock` mid-path and revalidates the RA list via `mwifiex_is_ralist_valid()`. Any caller assumptions about lock ownership must match the `__releases` annotation. Aggregate bookkeeping uses `aggr_num * 2` in `tx_info_aggr->aggr_num` and `tx_queued`, which is non-obvious and worth tracing elsewhere.
- Study notes: headroom handling is transport-sensitive: the aggregate reserves interface header length plus `txpd`, then pushes bus headroom back just before submit.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.h`
- Purpose: minimal header for 11n aggregation constants and entry points.
- Important symbols/config: `PKT_TYPE_AMSDU`, `MIN_NUM_AMSDU`, plus prototypes for aggregate/deaggregate functions.
- Integration role: exposes the TX aggregation and RX deaggregation boundary to the rest of the driver.
- Dependencies: `mwifiex_private`, `mwifiex_ra_list_tbl`, and skb handling from other modules.
- Risks/study notes: small but ABI-relevant inside the driver, since packet-type values must match firmware RX/TX descriptors and reorder logic.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.c`
- Purpose: RX-side 11n reorder engine plus A-MSDU dispatching and BA-response command generation.
- Important symbols/config: `mwifiex_11n_dispatch_amsdu_pkt()`, `mwifiex_11n_rx_reorder_pkt()`, reorder-table creation/deletion helpers, timer-based flush path, `mwifiex_cmd_11n_addba_{req,rsp_gen}()`, `mwifiex_ret_11n_addba_resp()`, and `mwifiex_11n_rxba_sync_event()`.
- Reorder model: each `(TA,TID)` gets a linear reorder window, simulated as circular by rotating the array when packets are dispatched. Timer expiry flushes buffered frames up to the last seen sequence number.
- Integration role: sits between firmware RX delivery and upper RX processing, and also manages RX-side BA negotiation state when ADDBA/DELBA flows occur.
- Dependencies: rx workqueue synchronization (`rx_proc_lock`/`rx_workqueue`), station sequence tracking, cfg80211/mac80211 A-MSDU conversion, WMM/BA tables, and firmware event TLVs.
- Risks: the reorder code is concurrency-heavy and timer-driven; deletion flushes pending packets before freeing state, so lock ordering with RX processing is critical. `MAX_TID_VALUE` is defined as `(2 << 11)` and `TWOPOW11` as `(2 << 10)`, which numerically equal 4096 and 2048; correct but easy to misread. `mwifiex_11n_rxba_sync_event()` does careful overflow checks, which suggests this event path is security-sensitive.
- Study notes: distinguish `PKT_TYPE_AMSDU` vs `PKT_TYPE_BAR` handling; BAR advances the window without enqueuing a payload.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.h`
- Purpose: public header for RX reorder/BA constants, flags, and prototypes.
- Important symbols/config: timer defaults, BA window constants, packet-type values, bit positions for ADDBA/DELBA fields, `enum mwifiex_rxreor_flags`, and helper `mwifiex_reset_11n_rx_seq_num()`.
- Integration role: defines the numeric protocol constants shared by BA command handling and reorder code, and exports cleanup/update/event handlers to the rest of `mwifiex`.
- Dependencies: `mwifiex_private`, host command/event types, and Linux timer/list infrastructure via included transitive headers.
- Risks: this header contains both `mwifiex_11n_get_rxreorder_tbl()` and `mwifiex_11n_get_rx_reorder_tbl()` declarations, mirroring the inconsistency seen in `11n.h`. The constants here directly affect sequence-window arithmetic and packet typing, so off-by-one edits would be high risk.
- Study notes: `TYPE_DELBA_SENT/RECEIVE` and `RXREOR_*` flags are the main knobs that drive cleanup and special-case reorder behavior.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Kconfig`
- Purpose: build-time configuration for the `mwifiex` core and transport-specific modules.
- Important symbols/config: `CONFIG_MWIFIEX` core tristate, plus `MWIFIEX_SDIO`, `MWIFIEX_PCIE`, and `MWIFIEX_USB` transport variants with bus dependencies.
- Dependencies: core depends on `CFG80211`; SDIO depends on `MMC`, PCIe on `PCI`, USB on `USB`. SDIO/PCIe select `FW_LOADER` and `WANT_DEV_COREDUMP`; USB selects `FW_LOADER`.
- Integration role: splits the driver into a reusable core module and separate bus frontends.
- Risks/study notes: only SDIO and PCIe select devcoredump support in the visible config. Module names exposed to userspace are documented here: `mwifiex`, `mwifiex_sdio`, `mwifiex_pcie`, `mwifiex_usb`.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/Makefile`
- Purpose: object composition for the `mwifiex` core and per-bus modules.
- Important symbols/config: `mwifiex-y` includes the main stack plus the visible 11n/11ac/11h files; transport modules are `mwifiex_sdio-y`, `mwifiex_pcie-y`, and `mwifiex_usb-y`. `obj-$(CONFIG_MWIFIEX*)` ties objects to Kconfig symbols.
- Dependencies: the core object aggregates protocol support, scan/join, STA/UAP command/event paths, cfg80211 hooks, and optional `debugfs.o` under `CONFIG_DEBUG_FS`.
- Integration role: shows that the visible files are part of the shared core, not transport-specific code. PCIe additionally builds `pcie_quirks.o`.
- Risks/study notes: `ccflags-y += -D__CHECK_ENDIAN` means sparse/endian annotations matter during builds; the packed and `__leXX` structures in the protocol files are intended to be checked. The object order also hints at layering: core protocol helpers are compiled before scan/join/STA/UAP flows that consume them.
