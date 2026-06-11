## `sources/bpf-next/net/wireless/scan.c`
- Purpose: core `cfg80211` scan/BSS database implementation. It owns BSS lifetime, RB-tree/list indexing, scan completion flow, scheduled-scan bookkeeping, IE merging/defragmentation, hidden-SSID handling, MBSSID/MLD expansion, and 6 GHz colocated-scan construction.
- Important symbols/config: `bss_entries_limit` module param; `bss_ref_get()/bss_ref_put()` and `__cfg80211_unlink_bss()` for lifetime; `cfg80211_gen_new_ie()`, `cfg80211_merge_profile()`, `cfg80211_defragment_element()`, `cfg80211_defrag_mle()` for IE/profile synthesis; `cfg80211_scan()`, `cfg80211_scan_6ghz()`, `___cfg80211_scan_done()` for split-scan flow; `__cfg80211_bss_update()`/`cfg80211_inform_bss_data()` for ingesting driver-reported beacons/probe responses.
- Dependencies/integration: tightly coupled to `cfg80211_registered_device`, `nl80211` messaging, driver ops (`rdev_scan`, `rdev_inform_bss`, sched-scan ops), 802.11 IE parsers/helpers, RCU, workqueues, and optional WEXT compatibility. Several helpers are exported for normal kernel users or KUnit.
- Risks/study notes: this file is correctness-sensitive around mixed locking (`bss_lock` + RCU), refcount propagation through `hidden_beacon_bss`/`transmitted_bss`, malformed IE length handling, and rehash/unlink paths. The 6 GHz/MBSSID/MLD code is especially dense: follow data flow from `cfg80211_inform_bss_data()` and `cfg80211_scan_6ghz()` when studying feature behavior.

## `sources/bpf-next/net/wireless/sme.c`
- Purpose: software SME for station/P2P-client connect, auth, assoc, roam, disconnect, and event delivery when drivers do not implement full `connect`/`disconnect`.
- Important symbols/config: `struct cfg80211_conn` state machine (`CFG80211_CONN_*`), `cfg80211_conn_scan()`, `cfg80211_conn_do_work()`, `cfg80211_sme_connect()/disconnect()`, `__cfg80211_connect_result()`, `cfg80211_connect_done()`, `__cfg80211_roamed()`, `cfg80211_disconnected()`, and `cfg80211_autodisconnect_wk()`.
- Dependencies/integration: consumes scan results via `cfg80211_get_bss()`, drives MLME auth/assoc/deauth helpers, publishes userspace events through `nl80211` and optional WEXT, and manages per-`wireless_dev` BSS references across links.
- Risks/study notes: state transitions are workqueue-driven and easy to race conceptually with scan completion, auth/assoc timeouts, and driver-provided connect results. Ownership rules are subtle: many APIs “consume” BSS references/events, and multi-link success/failure handling mutates `valid_links` and held BSS state.

## `sources/bpf-next/net/wireless/sysfs.c`
- Purpose: registers `/sys/class/ieee80211/<wiphy>/` and implements default readable attributes plus suspend/resume hooks for `wiphy` devices.
- Important symbols/config: `SHOW_FMT`-generated attributes (`index`, `macaddress`, `address_mask`), custom `name_show()`/`addresses_show()`, `ieee80211_class`, and PM callbacks `wiphy_suspend()`/`wiphy_resume()`.
- Dependencies/integration: bridges device core/class registration with cfg80211 internals; suspend path coordinates with RTNL, wiphy lock, wowlan config, `cfg80211_leave_all()`, `cfg80211_process_*()`, and driver `rdev_suspend()/resume()`.
- Risks/study notes: suspend behavior bifurcates on WoWLAN support and may force disconnect/leave paths before calling driver suspend. Resume explicitly ages cached scan results via `cfg80211_bss_age()`, so scan freshness depends on PM timing.

## `sources/bpf-next/net/wireless/sysfs.h`
- Purpose: small header exposing sysfs-class lifecycle for wireless core.
- Important symbols/config: `wiphy_sysfs_init()`, `wiphy_sysfs_exit()`, and `extern struct class ieee80211_class`.
- Dependencies/integration: consumed by cfg80211 core initialization/shutdown code; no logic here.
- Risks/study notes: ABI surface is minimal, but `ieee80211_class` is global shared state, so initialization order matters outside this snippet.

## `sources/bpf-next/net/wireless/tests/Makefile`
- Purpose: KUnit aggregation for cfg80211 tests.
- Important symbols/config: `cfg80211-tests-y += module.o fragmentation.o scan.o util.o chan.o`; build gated by `CONFIG_CFG80211_KUNIT_TEST`.
- Dependencies/integration: produces `cfg80211-tests.o` test module from the listed objects.
- Risks/study notes: test coverage here is selective; anything not listed is untested by this KUnit bundle.

## `sources/bpf-next/net/wireless/tests/chan.c`
- Purpose: KUnit coverage for `cfg80211_chandef_compatible()` and related channel-definition validity logic.
- Important symbols/config: synthetic 6 GHz channels, `struct chandef_compat_case`, parameterized suite `cfg80211-chandef-compat`, and puncturing/320 MHz compatibility cases.
- Dependencies/integration: exercises exported cfg80211 channel helpers only; imports `EXPORTED_FOR_KUNIT_TESTING`.
- Risks/study notes: focuses on compatibility semantics, especially 160/320 MHz primary-channel overlap and puncturing masks. It does not test invalid chandef construction beyond `cfg80211_chandef_valid()` expectations.

## `sources/bpf-next/net/wireless/tests/fragmentation.c`
- Purpose: KUnit tests for `cfg80211_defragment_element()`.
- Important symbols/config: four cases validate extension-element defragmentation, fragment stopping rules, multi-fragment assembly, and end-of-buffer behavior.
- Dependencies/integration: uses raw synthetic IE byte arrays and `for_each_element()` to verify parser-visible structure.
- Risks/study notes: tests emphasize the rule that only 255-byte segments continue fragmentation and that trailing unrelated fragments must be ignored; they do not cover error returns like `-ENOSPC`/`-EINVAL`.

## `sources/bpf-next/net/wireless/tests/module.c`
- Purpose: boilerplate module metadata for the cfg80211 KUnit test bundle.
- Important symbols/config: `MODULE_LICENSE("GPL")`, `MODULE_DESCRIPTION("tests for cfg80211")`.
- Dependencies/integration: linked into `cfg80211-tests.o`; no runtime logic.
- Risks/study notes: none beyond standard test-module packaging.

## `sources/bpf-next/net/wireless/tests/scan.c`
- Purpose: KUnit coverage for scan/BSS helpers, especially IE inheritance/generation, inform-BSS ingestion, ML STA profile expansion, and 6 GHz colocated-AP parsing.
- Important symbols/config: `gen_new_ie_cases`, `test_gen_new_ie[_malformed]`, `inform_bss_inc_counter()`, `test_inform_bss_ssid_only()`, parameterized `test_inform_bss_ml_sta()`, and `test_cfg80211_parse_colocated_ap()`. It uses `../../mac80211/ieee80211_i.h` helpers to build fragmented ML elements.
- Dependencies/integration: relies on the local wiphy fixture (`T_WIPHY`), cfg80211 exported KUnit helpers, skb builders, and direct visibility into cfg80211 scan internals.
- Risks/study notes: this is the best map for understanding `cfg80211_gen_new_ie()`, ML/RNR-derived BSS creation, and colocated AP parsing rules. Coverage is scenario-driven and validates output structure more than lifetime/locking behavior.

## `sources/bpf-next/net/wireless/tests/util.c`
- Purpose: provides a reusable KUnit fixture that allocates a minimal `wiphy` with configurable ops and 2.4 GHz channel data.
- Important symbols/config: `t_wiphy_init()` allocates `cfg80211_ops`, `wiphy_new_nm()`, and seeds `band_2ghz`; `t_wiphy_exit()` frees the wiphy and ops.
- Dependencies/integration: paired with `util.h` resource macros; intended as the backing fixture for scan/channel tests.
- Risks/study notes: fixture is intentionally minimal, so tests that assume richer band/capability state must populate it manually. Cleanup comments note missing stronger teardown assertions.

## `sources/bpf-next/net/wireless/tests/util.h`
- Purpose: shared test helpers and fixture definitions for cfg80211 KUnit tests.
- Important symbols/config: `channels_2ghz[]`, `struct t_wiphy_priv`, `T_WIPHY` resource macro, `t_wiphy_ctx()`, and `t_skb_remove_member()` for in-place skb structure surgery.
- Dependencies/integration: consumed by `tests/scan.c` and `tests/util.c`; assumes kernel helpers like `offsetofend`, `skb_trim`, and `kunit_alloc_resource`.
- Risks/study notes: `t_skb_remove_member()` is a compact but tricky memmove-based helper; tests using it implicitly depend on packed layout assumptions of the edited structure tail.

## `sources/bpf-next/net/wireless/trace.c`
- Purpose: tracepoint definition unit for wireless trace events.
- Important symbols/config: `CREATE_TRACE_POINTS` before including `"trace.h"`, guarded out for `__CHECKER__`.
- Dependencies/integration: this translation unit materializes tracepoints declared elsewhere; standard kernel tracing pattern.
- Risks/study notes: no logic, but build/link placement matters because only one TU should define the tracepoints.
