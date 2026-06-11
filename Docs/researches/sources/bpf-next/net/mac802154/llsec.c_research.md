# Research: sources/bpf-next/net/mac802154/llsec.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/llsec.c`
- Purpose: IEEE 802.15.4 link-layer security state management plus encrypt/decrypt paths for data/beacon frames.
- Important symbols: `mac802154_llsec_init/destroy`, `mac802154_llsec_{get,set}_params`, key/device/seclevel CRUD, `mac802154_llsec_encrypt`, `mac802154_llsec_decrypt`; helpers split state into keys, devices, device-keys, and per-frame security policy.
- Dependencies: Linux crypto API (`ccm(aes)`, `ctr(aes)`), `sk_buff`, 802.15.4 header helpers, RCU lists/hash tables, `rwlock_t` for params, per-device `spinlock_t` for replay state.
- Integration role: TX path (`tx.c`) calls `mac802154_llsec_encrypt`; RX path (`rx.c`) calls `mac802154_llsec_decrypt`; `mib.c` serializes management mutations via `sec_mtx`.
- Risks: mixed RCU/lock/spinlock lifetime rules are subtle; replay protection depends on `frame_counter` and per-device key mode; frame-counter code mixes BE storage with LE-on-wire conversion and is easy to misread; only some frame types are supported (`DATA`, `BEACON` on TX, MAC command security mostly TODO/limited).
- Study notes: key lookup matches both key-id mode and allowed frame types; authenticated modes use AEAD CCM with auth sizes 4/8/16 while pure ENC uses CTR; device lookup supports short and extended address indexes.
