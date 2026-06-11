# Research: sources/bpf-next/net/mac80211/key.c

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/key.c`
- Purpose: key lifecycle management for per-interface and per-station keys, including software crypto fallback, driver offload programming, default-key selection, rekey handling, tailroom accounting, RCU-safe replacement, and per-link key handling for MLO.
- Important symbols: `ieee80211_key_alloc()` builds cipher-specific state; `ieee80211_key_link()` is the public install path; `ieee80211_key_replace()` swaps old/new keys into `sdata`, `link`, or `sta` tables; `ieee80211_key_enable_hw_accel()` / `ieee80211_key_disable_hw_accel()` front the driver `set_key` op; `ieee80211_pairwise_rekey()` handles Extended Key ID and BA/session side effects; `ieee80211_free_keys()` and `ieee80211_free_sta_keys()` tear down all remaining keys.
- Dependencies/integration: uses crypto helpers from `aes_ccm.h`, `aes_cmac.h`, `aes_gmac.h`, `aes_gcm.h`; driver integration is through `drv_set_key()` and default-key callbacks; debug visibility goes through `debugfs_key.h`. `iface.c` stop paths and `link.c` link teardown depend on these functions to keep RX/TX safe during interface and link removal.
- Configuration/state model: `key->conf.link_id` determines per-link ownership; `KEY_FLAG_UPLOADED_TO_HARDWARE` and `KEY_FLAG_TAINTED` track offload state and unsafe rekey windows. Default unicast/multicast/mgmt/beacon keys are maintained separately through helper setters.
- Risks: tailroom counters are correctness-critical. The `crypto_tx_tailroom_needed_cnt` transition from `0 -> 1` forces `synchronize_net()` to avoid WARNs in SW encryption paths. Rekey paths intentionally reject identical key reinstall (`-EALREADY`) to avoid nonce reuse. Hardware-offload return code `1` is treated as “unsupported but usable in software” for some ciphers.
- MLO/link behavior: `ieee80211_key_enable_hw_accel()` skips programming keys on inactive links; `ieee80211_key_switch_links()` disables/re-enables per-link keys when active link sets change.
- Study notes: separate the three layers mentally: allocation/free (`ieee80211_key_alloc/free`), placement (`sdata->keys`, `link->gtk`, `sta->{ptk,gtk}`), and hardware state (`KEY_FLAG_UPLOADED_TO_HARDWARE` plus `drv_set_key`).
