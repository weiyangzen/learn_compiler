## `sources/bpf-next/net/mac80211/Makefile`
- Builds `mac80211.o` when `CONFIG_MAC80211` is enabled and defines the module’s object inventory; this is the high-level composition map for RX/TX, crypto, management, rate control, mesh, and tests.
- Important configuration gates: `CONFIG_MAC80211_LEDS`, `CONFIG_MAC80211_DEBUGFS`, `CONFIG_MAC80211_MESH`, `CONFIG_PM`, `CONFIG_MAC80211_RC_MINSTREL`. `obj-y += tests/` always descends into `tests/`.
- Integration role: selects optional feature objects and rate control pieces, adds `wbrf.o`, and injects `-I$(src)` for `trace.o` plus global `ccflags-y += -DDEBUG`.
- Risks/study notes: unconditional `-DDEBUG` changes compile-time behavior for the whole directory; this file is the quickest way to trace feature-to-object coupling and confirm which source files are conditional versus always linked.

## `sources/bpf-next/net/mac80211/aead_api.c`
- Purpose: common AEAD wrapper layer for encrypt/decrypt and key setup, used by higher-level AES-CCM/GCM helpers.
- Important symbols: `aead_encrypt()`, `aead_decrypt()`, `aead_key_setup_encrypt()`, `aead_key_free()`. Both data paths build in-place scatterlists of AAD, payload, and MIC and call `crypto_aead_*`.
- Dependencies: Linux crypto AEAD API, `scatterlist`, atomic allocation (`GFP_ATOMIC`), and authsize/reqsize from the chosen transform.
- Integration role: centralizes request allocation, AAD staging, nonce/IV passing, and authsize handling so protocol wrappers only provide algorithm name and framing.
- Risks/study notes: uses in-place SG buffers and assumes caller-provided `mic`/`data` buffers are sized correctly; decrypt rejects `data_len == 0`; `crypto_alloc_aead(..., CRYPTO_ALG_ASYNC)` explicitly excludes async implementations.

## `sources/bpf-next/net/mac80211/aead_api.h`
- Purpose: small public header exposing the AEAD helper surface to local mac80211 crypto wrappers.
- Important symbols: declarations for transform setup/free and encrypt/decrypt helpers using raw `u8 *` buffers and caller-supplied AAD/nonces.
- Dependencies: `<crypto/aead.h>` and `<linux/crypto.h>`.
- Integration role: shared contract for `aes_ccm.h` and `aes_gcm.h`.
- Risks/study notes: thin API with little type safety; buffer layout conventions are implicit and learned from the wrappers/callers.

## `sources/bpf-next/net/mac80211/aes_ccm.h`
- Purpose: inline IEEE 802.11-specific CCM adapter over the generic AEAD helpers.
- Important symbols/config: `CCM_AAD_LEN`, `ieee80211_aes_key_setup_encrypt()`, `ieee80211_aes_ccm_encrypt()`, `ieee80211_aes_ccm_decrypt()`, `ieee80211_aes_key_free()`.
- Dependencies: `aead_api.h`; assumes AAD starts with a big-endian 16-bit length and passes `aad + 2` with `be16_to_cpup((__be16 *)aad)`.
- Integration role: fixes the algorithm string to `"ccm(aes)"` and hides AEAD API details from 802.11 crypto call sites.
- Risks/study notes: `CCM_AAD_LEN` is defined but not used here; correctness depends on callers formatting the AAD buffer with a 2-byte length prefix.

## `sources/bpf-next/net/mac80211/aes_cmac.c`
- Purpose: computes AES-128-CMAC MICs for 802.11w BIP, with beacon-specific masking rules.
- Important symbols: `ieee80211_aes_cmac()`, `AAD_LEN`, static `zero[]`. It initializes a CMAC context, feeds AAD, conditionally zeroes beacon timestamp bytes, appends zeroed MIC space, finalizes, then truncates to `mic_len`.
- Dependencies: `crypto/aes-cbc-macs.h`, `net/mac80211.h`, `key.h`, beacon detection via `ieee80211_is_beacon()`.
- Integration role: management frame integrity helper for BIP-CMAC paths; encapsulates exact hashing layout required by 802.11.
- Risks/study notes: subtracts `mic_len` from `data_len` and assumes beacon frames have at least 8 timestamp bytes; malformed lengths would underflow or mis-hash.

## `sources/bpf-next/net/mac80211/aes_cmac.h`
- Purpose: declaration header for the CMAC MIC helper.
- Important symbols: `ieee80211_aes_cmac(...)` with explicit key type `struct aes_cmac_key`.
- Dependencies: `crypto/aes-cbc-macs.h`.
- Integration role: lets integrity-protection code call the CMAC implementation without re-exposing its internals.
- Risks/study notes: no constants here beyond the key type; actual framing rules live only in the `.c`.

## `sources/bpf-next/net/mac80211/aes_gcm.h`
- Purpose: inline IEEE 802.11 GCMP adapter over the generic AEAD helpers.
- Important symbols/config: `GCM_AAD_LEN`, `ieee80211_aes_gcm_encrypt()`, `ieee80211_aes_gcm_decrypt()`, `ieee80211_aes_gcm_key_setup_encrypt()`, `ieee80211_aes_gcm_key_free()`.
- Dependencies: `aead_api.h`, big-endian AAD length prefix convention, `IEEE80211_GCMP_MIC_LEN`.
- Integration role: pins the algorithm to `"gcm(aes)"` and standardizes GCMP MIC size and AAD extraction.
- Risks/study notes: like CCM, caller-visible AAD packing is critical and not enforced by types.

## `sources/bpf-next/net/mac80211/aes_gmac.c`
- Purpose: computes AES-GMAC MICs for BIP-GMAC-128/256 management protection.
- Important symbols/config: `ieee80211_aes_gmac()`, `ieee80211_aes_gmac_key_setup()`, `ieee80211_aes_gmac_key_free()`, `GMAC_AAD_LEN`, `GMAC_NONCE_LEN`.
- Dependencies: AEAD GCM implementation, `scatterlist`, AES block sizing, beacon detection, `IEEE80211_GMAC_MIC_LEN`.
- Integration role: builds a synthetic GCM authentication request with AAD + payload + zeroed MIC region, derives IV as `nonce || 0...01`, and reuses `crypto_aead_encrypt()` to produce GMAC.
- Risks/study notes: returns `-EINVAL` for frames shorter than MIC length; beacon path assumes an 8-byte timestamp to mask; auth length is encoded as `GMAC_AAD_LEN + data_len`, so callers must supply `data_len` including MIC trailer semantics expected here.

## `sources/bpf-next/net/mac80211/aes_gmac.h`
- Purpose: public header for GMAC-based BIP helpers.
- Important symbols/config: `GMAC_AAD_LEN`, `GMAC_NONCE_LEN`, and setup/compute/free declarations.
- Dependencies: `<linux/crypto.h>`.
- Integration role: local ABI for callers that need BIP-GMAC support.
- Risks/study notes: buffer ownership and nonce formatting rules are implicit and must be learned from `aes_gmac.c`.

## `sources/bpf-next/net/mac80211/agg-rx.c`
- Purpose: RX-side A-MPDU block-ack session lifecycle, including AddBA parsing/response, reorder-buffer allocation, timeout handling, and stop paths.
- Important symbols: `__ieee80211_start_rx_ba_session()`, `__ieee80211_stop_rx_ba_session()`, exported helpers `ieee80211_stop_rx_ba_session()`, `ieee80211_manage_rx_ba_offl()`, `ieee80211_rx_ba_timer_expired()`, plus AddBA extension helpers.
- Dependencies: `sta_info`, `driver-ops`, timers, RCU, workqueueing on `sta->ampdu_mlme.work`, and management frame encoding/parsing APIs (`ieee80211_mgmt_ba`, `ieee80211_11_parse_elems`, `ieee80211_send_delba`).
- Integration role: arbitrates between firmware-offloaded reordering (`SUPPORTS_REORDERING_BUFFER`) and mac80211-owned reorder state, and bridges peer ADDBA frames to driver `ampdu_action()` callbacks.
- Risks/study notes: concurrency is central: RCU-protected `tid_rx`, timer teardown, and workqueue-driven state transitions must stay consistent; buffer-size handling is capability-dependent across HT/HE/EHT/S1G and easy to regress.

## `sources/bpf-next/net/mac80211/agg-tx.c`
- Purpose: TX-side A-MPDU negotiation and teardown, covering ADDBA request/response exchange, driver callbacks, queue gating, pending-frame splicing, and timeout-driven cleanup.
- Important symbols: `ieee80211_start_tx_ba_session()`, `__ieee80211_stop_tx_ba_session()`, `ieee80211_process_addba_resp()`, exported BAR/start/stop callbacks, and queue helpers like `ieee80211_stop_queue_agg()` / `ieee80211_agg_splice_packets()`.
- Dependencies: `driver-ops`, `wme.h`, station/TXQ state, timers, RCU, `synchronize_net()`, and management action frame builders.
- Integration role: coordinates the three-way state machine between mac80211, peer responses, and driver `ampdu_action()` readiness; it also preserves ordering by stopping TXQs and moving pending packets between per-TID and per-queue lists.
- Risks/study notes: heavy state-bit logic (`WANT_START`, `DRV_READY`, `SENT_ADDBA`, `RESPONSE_RECEIVED`, `STOPPING`) is the main audit target; races around timeout expiry vs response arrival vs stop requests are explicitly handled and easy to break.

## `sources/bpf-next/net/mac80211/airtime.c`
- Purpose: airtime estimation utilities for RX/TX accounting across legacy, HT, VHT, HE, and EHT rates.
- Important symbols/config: large macro-generated `airtime_mcs_groups[]`, `ieee80211_calc_rx_airtime()`, `ieee80211_calc_tx_airtime()`, `ieee80211_calc_expected_tx_airtime()`, and helpers that translate `rate_info` / `ieee80211_tx_rate` into synthetic RX status.
- Dependencies: `net/mac80211.h`, station TX stats, band bitrate tables from `wiphy`, and encoding metadata such as GI, NSS, bandwidth, MCS index.
- Integration role: provides common duration estimates used for airtime fairness/accounting and expected transmission-cost heuristics; supports both reported TX retry chains and station last-rate state.
- Risks/study notes: correctness depends on the macro tables and enum/value alignment comments being true; unsupported/invalid combinations return `0`, so missing metadata silently degrades accounting.

## `sources/bpf-next/net/mac80211/cfg.c`
- Purpose: visible portion is the main cfg80211 glue for mac80211, implementing interface management, key/station/AP/NAN/mesh configuration, channel/radar/CSA/color-change flows, power/rate settings, and finally wiring `mac80211_config_ops`.
- Important symbols: `mac80211_config_ops`; key helpers (`ieee80211_add_key`, `ieee80211_get_key`), AP lifecycle (`ieee80211_start_ap`, `ieee80211_change_beacon`, `ieee80211_stop_ap`), station lifecycle (`ieee80211_add_station`, `ieee80211_change_station`), channel switch/color change finalizers, scan/ROC hooks, TX power, bitrate mask, NAN helpers, and many `drv_*` callouts.
- Dependencies: broad internal surface: `ieee80211_i.h`, `driver-ops.h`, rate/mesh/WME helpers, RCU, cfg80211 data structures, link-aware MLO objects, timers/workqueues, and numerous capability flags from both wiphy and hardware.
- Integration role: this is the policy/translation layer between cfg80211 userspace operations and mac80211/driver state machines. It validates inputs, stores config in `sdata/link_conf/sta`, triggers local notifications, and delegates hardware actions through `drv_*` hooks.
- Risks/study notes: this file is state-dense and cross-cutting; the highest-risk areas in the visible code are MLO link handling, RCU ownership of beacon/template objects, AP CSA/color-change sequencing, and capability-gated branches where userspace-visible behavior changes based on many feature flags.
