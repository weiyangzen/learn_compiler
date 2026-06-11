# Research: sources/bpf-next/drivers/net/ovpn/crypto_aead.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/crypto_aead.h`
Small interface header exposing AEAD encrypt/decrypt entry points, key-slot construction/destruction, and algorithm introspection. It depends on `crypto.h` and skbuff types and is the bridge between generic crypto-state management and AEAD-specific implementation. Study notes: the API is intentionally narrow; lifetime management of returned key slots is handled through the generic kref helpers in `crypto.h`.
