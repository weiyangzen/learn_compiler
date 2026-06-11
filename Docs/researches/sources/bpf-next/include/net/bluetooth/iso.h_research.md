# Research: sources/bpf-next/include/net/bluetooth/iso.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/iso.h`
- Purpose: ISO socket addressing definitions for Bluetooth ISO/BIS usage.
- Important symbols: `ISO_DEFAULT_MTU`, `ISO_MAX_NUM_BIS`, `struct sockaddr_iso_bc`, and `struct sockaddr_iso` with flexible-array broadcast info.
- Dependencies/integration: builds on `bdaddr_t` and is the socket-address ABI for ISO-capable Bluetooth paths.
- Risks/study notes: small but ABI-relevant. `sockaddr_iso` uses a flexible array member, so callers must size buffers carefully when including BIS selection data.
