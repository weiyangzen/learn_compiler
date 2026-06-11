# Research: sources/bpf-next/drivers/net/ovpn/crypto.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/crypto.h`
Shared crypto state definitions for OVPN: key directions/configs, reset payloads, `ovpn_crypto_key_slot`, and `ovpn_crypto_state`. Important inline helpers are refcount hold/put, state init, primary-slot fetch, and lookup by key ID with RCU-safe temporary references. It integrates all encryption/decryption, key management, and netlink control paths. Study notes: key slots carry both crypto handles and packet-ID replay/xmit state; lookup helpers deliberately return held references so callers own lifetime across async crypto.
