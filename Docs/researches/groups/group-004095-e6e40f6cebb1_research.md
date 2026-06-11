## `sources/bpf-next/net/mac80211/sta_info.c`
- Purpose: core mac80211 station lifecycle/lookup/state/powersave implementation. It allocates `struct sta_info`, inserts/removes STAs from RCU-protected hash/list structures, manages per-link MLO state, powersave/TIM behavior, airtime/accounting, and exports user-visible station statistics.
- Important symbols/configuration: `sta_rht_params` and `link_sta_rht_params` define two rhashtable namespaces keyed by MAC address; `__sta_info_alloc()`, `sta_info_insert_*()`, `__sta_info_destroy*()` implement the ownership/lifetime rules documented at the top; `_sta_info_move_state()` enforces legal `IEEE80211_STA_*` transitions and mirrors them into flag bits; `__sta_info_recalc_tim()` and PS delivery helpers implement AP/mesh buffering rules; `sta_set_sinfo()` / `sta_set_link_sinfo()` assemble cfg80211 station stats; MLO support is centered around `deflink`, `sta->link[]`, `ieee80211_sta_allocate_link()`, `ieee80211_sta_activate_link()`, and `sta_accumulate_removed_link_stats()`.
- Dependencies/integration: tightly coupled to `sta_info.h` data layout, driver callbacks in `driver-ops.h` (`drv_sta_state`, `drv_change_sta_links`, `drv_release_buffered_frames`, etc.), rate control in `rate.h`, mesh/debugfs helpers, and cfg80211 notifications (`cfg80211_new_sta`, `cfg80211_del_sta_sinfo`). Lookup and visibility are RCU-based; many paths require the wiphy mutex (`lockdep_assert_wiphy`).
- Risks: the code mixes RCU, workqueues, timers, per-CPU stats, and driver callbacks, so ordering bugs are the main hazard. `sta_info_insert_rcu()` intentionally transfers ownership and may free on failure; callers must respect that contract. State/flag duplication (`sta_state` plus `_flags`) must stay synchronized. MLO link removal must preserve accumulated stats and aggregate limits or userspace/driver views will drift.
- Study notes: read the top-of-file lifetime rules first, then trace the happy path `sta_info_alloc()` -> `sta_info_insert_finish()` -> `_sta_info_move_state()` -> `__sta_info_destroy()`. For behavior questions, separate three concerns: global STA visibility (hash/list), protocol state (`AUTH`/`ASSOC`/`AUTHORIZED`), and AP-side powersave buffering/TIM management.

## `sources/bpf-next/net/mac80211/sta_info.h`
- Purpose: declares the station/link data model, flag space, aggregation structs, fast-tx/rx cache structs, fragment cache, stats encoding helpers, and public APIs used by the rest of mac80211.
- Important symbols/configuration: `enum ieee80211_sta_info_flags` is the central flag namespace; `struct sta_info` is the master per-peer object and embeds `struct ieee80211_sta` last for driver ABI layout; `struct link_sta_info` holds per-link MLO state/stats; `struct sta_ampdu_mlme`, `tid_ampdu_tx`, and `tid_ampdu_rx` define BA session state; `STA_MAX_TX_BUFFER`, `STA_TX_BUFFER_EXPIRE`, and `STA_INFO_CLEANUP_INTERVAL` tune AP powersave buffering; `sta_stats_encode_rate()` and `STA_STATS_FIELD_*` pack RX rate information into a compact `u32`.
- Dependencies/integration: includes kernel list/workqueue/rhashtable/u64-stats machinery plus `key.h`; exported inline helpers (`set_sta_flag`, `test_sta_flag`, `for_each_sta_info`, `for_each_link_sta_info`) encode the expected concurrency model for all users.
- Risks: `struct sta_info` layout is sensitive because embedded/public fields are shared with drivers and fast paths. Comments explicitly mark which fields are RX-only, TX-only, RCU-managed, or lock-protected; violating those rules would create data races. The flag helpers forbid direct use of `AUTH`/`ASSOC`/`AUTHORIZED` through generic setters because those are tied to state machine transitions.
- Study notes: this header is the map for understanding `sta_info.c`. Pay attention to comments around lifetime and locking of A-MPDU structs, the MLO `deflink`/`link[]` model, and the distinction between public `ieee80211_sta` state and internal `sta_info` bookkeeping.

## `sources/bpf-next/net/mac80211/status.c`
- Purpose: handles TX completion/status processing, including irq-safe queueing, retry/ACK accounting, filtered-frame recovery for sleeping stations, radiotap monitor reporting, ack-cookie completion, and low-ACK loss detection.
- Important symbols/configuration: `ieee80211_tx_status_irqsafe()` defers status handling to tasklet context; `ieee80211_handle_filtered_frame()` is the AP powersave retry/buffer path for frames rejected because the STA slept; `ieee80211_tx_status_ext()` is the main entry point and updates `sta->deflink.status_stats` plus rate control; `__ieee80211_tx_status()` handles non-encap skb-specific bookkeeping, BAR retry logic, and monitor injection; `STA_LOST_PKT_THRESHOLD` / `STA_LOST_PKT_TIME` define packet-loss CQM heuristics.
- Dependencies/integration: depends on `sta_info` lookup/state, rate control callbacks, cfg80211 tx-status reporting, monitor/radiotap formatting, TDLS teardown resend handling, and AP powersave code in `sta_info.c`. Status paths also update airtime AQL pending counters through `ieee80211_sta_update_pending_airtime()`.
- Risks: this is an ordering-sensitive boundary between driver status callbacks and mac80211 software state. The filtered-frame comments document a real race between RX sleep indication and TX status; drivers must preserve ordering assumptions. Status handling also bifurcates on injected vs HW-encapsulated vs normal frames, so stats and skb lifetime rules differ by path.
- Study notes: follow three layers separately: immediate irq-safe enqueue, generic `ieee80211_tx_status_ext()` accounting, and skb-specific cleanup/reporting in `__ieee80211_tx_status()`. The file is also a good place to understand how mac80211 turns TX failures into PS buffering, BAR retries, cfg80211 notifications, and monitor radiotap metadata.

## `sources/bpf-next/net/mac80211/tdls.c`
- Purpose: implements TDLS management frame construction, setup/teardown orchestration, capability/IE composition, link enable/disable operations, and TDLS channel-switch request/response handling.
- Important symbols/configuration: `ieee80211_tdls_add_*()` helpers build TDLS IEs (extended capabilities, supported channels, operating classes, WMM params, link ID, HT/VHT/HE/EHT capability blocks); `ieee80211_tdls_build_mgmt_packet_data()` allocates and populates management/data-encapsulated TDLS packets; `ieee80211_tdls_mgmt_setup()` and `_teardown()` impose queue/peer-state sequencing; `ieee80211_tdls_oper()` toggles authorized direct-link use; channel switching is driven by `ieee80211_tdls_channel_switch()`, `ieee80211_process_tdls_channel_switch_*()`, and template builders.
- Dependencies/integration: relies on managed-station `sdata->u.mgd` state, STA objects from `sta_info`, driver ops for discovery protection and TDLS channel switching, rate control updates on bandwidth changes, and cfg80211/wiphy regulatory helpers for allowed off-channel operation.
- Risks: setup/teardown sequencing is delicate because traffic must be forced through the AP until direct peer auth is complete, and teardown may need resend-via-AP fallback if direct ACK fails. Channel-switch parsing validates operating class/channel/IEs manually and can reject malformed or unsupported requests. TDLS state is split across user-triggered nl80211 operations, per-peer STA flags, delayed work, and pending skb tracking.
- Study notes: treat the file as two subsystems: management frame synthesis and operational state transitions. The IE builders are valuable for understanding what capabilities TDLS exposes; the `ieee80211_tdls_oper()` path shows how authorization and queue draining are coordinated with STA removal.

## `sources/bpf-next/net/mac80211/tests/Makefile`
- Purpose: registers the mac80211 KUnit objects and gates the combined test module on `CONFIG_MAC80211_KUNIT_TEST`.
- Important symbols/configuration: `mac80211-tests-y += module.o util.o elems.o mfp.o tpe.o chan-mode.o s1g_tim.o`; `obj-$(CONFIG_MAC80211_KUNIT_TEST) += mac80211-tests.o`.
- Dependencies/integration: integrates with kbuild’s composite-object mechanism; each listed source contributes to a single `mac80211-tests.o` test module.
- Risks: missing a file here silently drops a test from the built module; ordering is usually not semantically important, but the object list defines what is linked.
- Study notes: use this file as the inventory of KUnit coverage visible in this subset.

## `sources/bpf-next/net/mac80211/tests/chan-mode.c`
- Purpose: parameterized KUnit coverage for `ieee80211_determine_chan_mode()`, especially downgrade/error behavior across HT/VHT/HE/EHT capability mismatches and bandwidth constraints.
- Important symbols/configuration: `determine_chan_mode_cases[]` encodes scenario-driven expectations, including strict-mode behavior, BSS membership selectors, VHT/HE basic MCS requirements, EHT puncturing, and expected `conn.mode` / `conn.bw_limit`; `test_determine_chan_mode()` builds synthetic BSS IEs and asserts either an error or downgraded connection mode.
- Dependencies/integration: uses the test harness from `util.h` (`T_SDATA(test)`), fake `cfg80211_bss` IE blobs, and directly toggles hardware flags like `IEEE80211_HW_DISALLOW_PUNCTURING` and `IEEE80211_HW_STRICT`.
- Risks: this test depends on hand-authored IE byte arrays, so future IE format or capability interpretation changes can make failures hard to diagnose. It also intentionally checks downgrade semantics, so behavior changes may be valid but will require careful expectation updates.
- Study notes: this is a high-signal spec for connection-mode negotiation policy. The case table documents what mac80211 treats as fatal, what it downgrades, and how userspace-provided selectors alter validation.

## `sources/bpf-next/net/mac80211/tests/elems.c`
- Purpose: KUnit regression test for element defragmentation/parsing of fragmented EHT Multi-Link Elements and nested per-STA profiles.
- Important symbols/configuration: `mle_defrag()` builds a synthetic skb containing a fragmented MLE plus fragmented STA profile using `ieee80211_fragment_element()`, then parses with `ieee802_11_parse_elems_full()` and checks `ml_basic`, `ml_basic_len`, `prof`, and `sta_prof_len`.
- Dependencies/integration: uses internal parser declarations from `../ieee80211_i.h` and depends on the parser understanding extension-element fragmentation semantics.
- Risks: the test asserts exact reconstructed lengths, so parser refactors that preserve meaning but change normalization may require updates. It also allocates/pads a raw skb and writes bytes manually, which is precise but brittle.
- Study notes: useful for understanding how mac80211 expects fragmented MLE and per-STA-profile payloads to be reassembled before higher-level ML parsing.

## `sources/bpf-next/net/mac80211/tests/mfp.c`
- Purpose: KUnit matrix for management frame protection acceptance/drop policy in `ieee80211_drop_unencrypted_mgmt()`.
- Important symbols/configuration: `accept_mfp_cases[]` spans public actions, protected-dual actions, deauth/disassoc exceptions, robust action frames, association state, unicast/multicast, decrypted state, and MFP-enabled STA flags; `accept_mfp()` synthesizes skb headers and checks the returned `ieee80211_rx_result`.
- Dependencies/integration: pulls internal headers `ieee80211_i.h` and `sta_info.h`, uses `set_sta_flag()` and direct `sta._flags` manipulation to model peer state, and uses KUnit skb helpers.
- Risks: static `struct sta_info sta` is reset manually, so the test only covers the specific fields needed by the drop logic. Because results are exact enum values, any policy change will surface here immediately.
- Study notes: the case table doubles as executable documentation for MFP policy, especially the distinction between public vs protected-dual frames and the special allowance for deauth/disassoc before keys exist.

## `sources/bpf-next/net/mac80211/tests/module.c`
- Purpose: minimal boilerplate declaring the mac80211 KUnit module’s license and description.
- Important symbols/configuration: `MODULE_LICENSE("GPL")`, `MODULE_DESCRIPTION("tests for mac80211")`.
- Dependencies/integration: linked into `mac80211-tests.o` via the test Makefile to provide module metadata.
- Risks: none beyond standard module metadata correctness.
- Study notes: no behavioral content; purely build/module plumbing.

## `sources/bpf-next/net/mac80211/tests/s1g_tim.c`
- Purpose: KUnit coverage for S1G TIM partial virtual bitmap decoding across block, single-AID, and OLB encodings, including inverse mode.
- Important symbols/configuration: helper macros/functions (`BC`, `pvb_add_block_bitmap()`, `pvb_add_single_aid()`, `pvb_add_olb()`) construct synthetic TIM payloads; `check_all_aids()` exhaustively validates `ieee80211_s1g_check_tim()` for AIDs 1..128; six test cases mirror Annex L-style examples.
- Dependencies/integration: exercises the public TIM decoder in `<linux/ieee80211.h>` style data structures without needing broader mac80211 context. Uses bitmap helpers heavily for expected-set construction.
- Risks: the test is byte-level and encoding-specific, so any future support for optional ADE mode or alternative parsing paths would need separate coverage. `dump_tim_bits()` is diagnostic-only but adds useful failure context.
- Study notes: this file is a compact reference for S1G TIM encoding shapes and inverse semantics. The helpers make it easy to map encoded octets back to expected AID sets.
