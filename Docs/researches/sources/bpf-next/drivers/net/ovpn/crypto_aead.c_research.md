# Research: sources/bpf-next/drivers/net/ovpn/crypto_aead.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/crypto_aead.c`
Implements actual AEAD encryption/decryption for OVPN packets, including temporary request/IV/SG layout, packet framing, nonce construction, packet-ID use, and algorithm instantiation. Core paths are `ovpn_aead_encrypt()`, `ovpn_aead_decrypt()`, `ovpn_aead_crypto_key_slot_new()`, and helper sizing/alignment routines for embedding `aead_request` plus scatterlists in one allocation. Dependencies are kernel AEAD crypto APIs, skb SG mapping, OpenVPN protocol constants (`OVPN_OPCODE_SIZE`, nonce sizes), packet-ID helpers, and the async completion callbacks declared in `io.c`. Risks/study notes: assumptions are strict about IV size (`OVPN_NONCE_SIZE`) and max frag count; supported algorithms are only AES-GCM and ChaCha20-Poly1305, both with fixed 16-byte auth tags.
