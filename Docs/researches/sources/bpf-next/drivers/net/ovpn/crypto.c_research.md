# Research: sources/bpf-next/drivers/net/ovpn/crypto.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/crypto.c`
Manages higher-level OpenVPN key-slot state around AEAD key objects. It provides RCU-based destruction (`ovpn_crypto_key_slot_release()`), slot reset/delete/swap operations, whole-state release, key-ID kill logic, and non-sensitive config export through `ovpn_crypto_config_get()`. Dependencies are the AEAD slot constructor/destructor in `crypto_aead.c`, packet-ID state, spinlocks, and RCU/kref primitives. Risks/study notes: slot indexing is indirect through `primary_idx`, so “swap” is a primary-index flip rather than pointer exchange; `ovpn_crypto_kill_key()` assumes slot pointers are present when dereferenced inside the lock.
