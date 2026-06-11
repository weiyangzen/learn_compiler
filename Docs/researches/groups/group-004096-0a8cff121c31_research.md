## `sources/bpf-next/net/mac80211/tests/tpe.c`
- Purpose: KUnit coverage for 6 GHz TPE handling logic, specifically subchannel offset calculation and PSD array reordering across channel-width translations.
- Important symbols: `subchan_offset_cases[]` drives `ieee80211_calc_chandef_subchan_offset()`, and `psd_reorder_cases[]` drives `ieee80211_rearrange_tpe_psd()`. `KUNIT_ARRAY_PARAM_DESC(...)` generates parameterized test inputs from the case arrays.
- Configuration/data model: Uses static synthetic 6 GHz channels (`chan6g_1`, `chan6g_33`, `chan6g_61`) and explicit `cfg80211_chan_def` initializers for `20`, `40`, `160`, `320`, and `80P80` widths. PSD tests encode expected masking with `127` sentinels in unused entries.
- Dependencies: `kunit/test.h`, internal mac80211 declarations from `../ieee80211_i.h`, and exported-for-test helpers via `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.
- Integration role: Serves as regression coverage for channel-layout sensitive parsing/reordering logic used when applying transmitted power envelope constraints to actual operating bandwidth.
- Risks: Test data intentionally includes comments noting some `80+80` definitions are “not really valid”; that is fine for unit isolation, but it means these tests validate algorithmic behavior more than standards-valid end-to-end configurations.
- Study notes: The expected offsets encode the channel packing model directly; the PSD reorder cases are the best quick reference for how an AP-wide PSD map is cropped or rotated when the used chandef is a subset of the AP chandef.

## `sources/bpf-next/net/mac80211/tests/util.c`
- Purpose: Shared KUnit fixture builder for mac80211 tests, constructing a minimal `ieee80211_sub_if_data`/`wiphy` environment with basic 2.4 GHz and 5 GHz band capabilities.
- Important symbols: `t_sdata_init()` allocates and wires `struct t_sdata`; `t_sdata_exit()` frees the per-band channel/rate arrays and top-level objects. `channels_2ghz[]`, `channels_5ghz[]`, `bitrates[]`, and `sband_capa_5ghz[]` are the core canned capability datasets.
- Configuration: The fixture sets station mode (`NL80211_IFTYPE_STATION`), creates `deflink`, installs 2 GHz and 5 GHz `supported_band` entries, enables HT on non-6 GHz bands, VHT only on 5 GHz, and installs HE/EHT iftype capability data with up to 4 NSS.
- Dependencies: Linux/mac80211 headers plus KUnit and `util.h`. Uses helpers/macros such as `kzalloc_obj`, `kmemdup`, `cpu_to_le16`, and `ieee80211_set_sband_iftype_data()`.
- Integration role: Lets unit tests exercise internal mac80211 code that expects realistic `wiphy`, band, rate, and capability wiring without a full device or hwsim instance.
- Risks: There is duplicated `bitrates` allocation before and inside the band `switch`, so the first per-band allocation is overwritten and leaked within this fixture. Coverage is also intentionally narrow: only 2 GHz and limited 5 GHz channels are present, with no 6 GHz band fixture.
- Study notes: The large `sband_capa_5ghz[]` block is effectively a reusable capability template; it mirrors hwsim-derived HE/EHT advertisement structure and is useful for understanding how tests expose advanced PHY support.

## `sources/bpf-next/net/mac80211/tests/util.h`
- Purpose: Public test-fixture header for the mac80211 KUnit helpers implemented in `util.c`.
- Important symbols: `struct t_sdata` packages `sdata`, `wiphy`, embedded `ieee80211_local`, opaque `ctx`, and two `ieee80211_supported_band` instances. `T_SDATA(test)` is a resource-allocation macro wrapping `kunit_alloc_resource(...)`.
- Dependencies: Includes internal mac80211 state definitions via `../ieee80211_i.h`; relies on KUnit resource lifecycle APIs used inside the macro.
- Integration role: Standardizes setup/teardown across tests by making fixture allocation one expression and binding it to KUnit-managed cleanup.
- Risks: The macro hides allocation and assertion side effects; callers need to understand that it returns a managed resource-backed object, not a plain stack or heap allocation.
- Study notes: `ctx` is reserved scratch space for tests but is unused in the visible implementation; the main value here is the shape of the lightweight fake device state that tests can rely on.

## `sources/bpf-next/net/mac80211/tkip.c`
- Purpose: TKIP key-mixing, IV formatting, encryption/decryption glue, and exported helpers for phase-1/phase-2 key material generation in mac80211.
- Important symbols: `tkip_sbox[256]` and `tkipS()` implement the TKIP/AES-derived substitution step. `tkip_mixing_phase1()` computes cached 80-bit `P1K`; `tkip_mixing_phase2()` expands to the per-packet RC4 key. Public entry points include `ieee80211_tkip_add_iv()`, `ieee80211_get_tkip_p1k_iv()`, `ieee80211_get_tkip_rx_p1k()`, `ieee80211_get_tkip_p2k()`, `ieee80211_tkip_encrypt_data()`, and `ieee80211_tkip_decrypt_data()`.
- Configuration/state: `PHASE1_LOOP_COUNT` is fixed at 8. TX-side caching lives in `key->u.tkip.tx` and is protected by `txlock`; RX replay and phase-1 state are per queue in `key->u.tkip.rx[queue]`. IV encoding uses TKIP’s split `iv16`/`iv32` layout and extended IV bit.
- Dependencies: Internal key and driver layers via `driver-ops.h`, `key.h`, `wep.h`, and `tkip.h`; Linux helpers for endian/unaligned access; ARC4/WEP routines for the actual stream cipher operation.
- Integration role: This is the implementation behind TKIP software crypto paths and hardware-assist coordination, including `drv_update_tkip_key()` when a driver can upload phase-1 results.
- Risks: Security-sensitive legacy code with concurrency and replay-state subtleties. Correctness depends on lock discipline, skb layout assumptions in `ieee80211_get_tkip_p2k()`, and correct handling of the `only_iv` fast path and hardware-uploaded phase-1 state transitions.
- Study notes: The code is structured around the spec’s two-phase mixing split. The most important behavior detail is that TX caches `P1K` by `iv32`, while RX rejects replay before decryption and may notify hardware with freshly computed `P1K` when needed.

## `sources/bpf-next/net/mac80211/tkip.h`
- Purpose: Small public/internal header exposing TKIP encrypt/decrypt interfaces and decrypt status codes.
- Important symbols: `ieee80211_tkip_encrypt_data()`, `ieee80211_tkip_decrypt_data()`, and the result enum values `TKIP_DECRYPT_OK`, `TKIP_DECRYPT_NO_EXT_IV`, `TKIP_DECRYPT_INVALID_KEYIDX`, `TKIP_DECRYPT_REPLAY`.
- Dependencies: `linux/types.h`, `linux/crypto.h`, and internal `key.h` for `struct ieee80211_key`.
- Integration role: Defines the contract consumed by other mac80211 components needing TKIP payload processing.
- Risks: The API surface is small but low-level: callers must pass correctly positioned payload pointers and lengths, queue index, and output replay-state storage.
- Study notes: This header intentionally does not expose the internal mixing helpers or `tkip_ctx`; the visible contract is packet-oriented, with replay/error outcomes encoded as negative integers.

## `sources/bpf-next/net/mac80211/trace.c`
- Purpose: Compilation unit that instantiates mac80211 tracepoints and, when enabled, bridges formatted log messages into both printk-style output and trace events.
- Important symbols: `CREATE_TRACE_POINTS` before including `trace.h` emits the tracepoint definitions. Under `CONFIG_MAC80211_MESSAGE_TRACING`, helpers `__sdata_info()`, `__sdata_dbg()`, `__sdata_err()`, and `__wiphy_dbg()` build `struct va_format` objects and feed `trace_mac80211_*` events.
- Dependencies: `linux/module.h`, `net/cfg80211.h`, local `driver-ops.h`, `debug.h`, `trace.h`, and `trace_msg.h`.
- Integration role: Central glue point for the `TRACE_EVENT` declarations in the headers; also provides runtime message tracing hooks used alongside normal kernel logging.
- Risks: Varargs formatting paths must preserve `va_list` lifetime exactly across printk/trace use. Behavior is compile-time gated, so observability differs materially with `CONFIG_MAC80211_MESSAGE_TRACING`.
- Study notes: `trace.c` itself is thin; most semantics live in the trace headers. Its main importance is that it turns those macro declarations into actual tracepoint objects and optional log-to-trace adapters.

## `sources/bpf-next/net/mac80211/trace.h`
- Purpose: Main mac80211 tracepoint definition header, covering driver callbacks, driver-invoked API calls, and selected internal events.
- Important symbols/configuration: Core field/print helper macros include `LOCAL_*`, `STA_*`, `VIF_*`, `__CHANDEF_*`, `CHANCTX_*`, `KEY_*`, and `AMPDU_ACTION_*`. `TRACE_SYSTEM` is `mac80211`, and the usual multi-read guard plus `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` trailer make it consumable by the trace infrastructure.
- Dependencies: `linux/tracepoint.h`, public `net/mac80211.h`, and internal `ieee80211_i.h`. Many event layouts depend directly on mac80211 internal structs such as `ieee80211_local`, `ieee80211_sub_if_data`, `ieee80211_chanctx`, `ieee80211_bss_conf`, `txq_info`, and more.
- Integration role: Provides a large instrumentation surface for driver operations (`drv_*` events such as config, keying, scan, channel switch, TWT, NAN, link changes), API callbacks (`api_*` events), and internal queue/control flow (`wake_queue`, `stop_queue`). The macros normalize how common objects are encoded into trace records.
- ABI/binary-tooling relevance: Although tracepoints are not a stable UAPI in the same sense as netlink, the event field layout and names are effectively tooling-facing ABI for tracing consumers, perf, and BPF programs attached to these tracepoints.
- Risks: Very macro-dense and tightly coupled to structure fields, so internal struct refactors can silently break trace compilation or change event semantics. Some `TP_printk` strings include trailing newlines, and event volume can be high. The `drv_switch_vif_chanctx` dynamic-array packing is especially worth reading carefully because it serializes a custom packed structure.
- Study notes: Best approached in layers: first understand the common field macros, then the event classes (`DECLARE_EVENT_CLASS`), then the individual `TRACE_EVENT`/`DEFINE_EVENT` instances. The file is primarily schema, not runtime logic.

## `sources/bpf-next/net/mac80211/trace_msg.h`
- Purpose: Separate tracepoint schema for formatted message tracing, used only when `CONFIG_MAC80211_MESSAGE_TRACING` is enabled.
- Important symbols/configuration: `TRACE_SYSTEM` is `mac80211_msg`. `DECLARE_EVENT_CLASS(mac80211_msg_event, ...)` stores a formatted string using `__vstring`/`__assign_vstr`, and concrete events are `mac80211_info`, `mac80211_dbg`, and `mac80211_err`.
- Dependencies: `linux/tracepoint.h`, `net/mac80211.h`, and internal `ieee80211_i.h`; instantiated via inclusion from `trace.c`.
- Integration role: Complements the structured tracepoints in `trace.h` by capturing free-form human-readable debug/info/error messages as trace events.
- Risks: Because payload is formatted text rather than structured fields, downstream tooling gets less schema stability and more string-parsing burden. Compile-time gating means this channel may be absent in many builds.
- Study notes: This file is small but important for observability: it shows the exact bridge between printk-style diagnostics and trace buffers, with formatting performed at trace emission time from a live `va_format`.
