# Research: sources/bpf-next/include/linux/turris-signing-key.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/turris-signing-key.h`
- Purpose: optional key-subtype interface for Turris device-backed signing keys.
- Important symbols/configuration: under `CONFIG_KEYS`, `struct turris_signing_key_subtype` defines sizes, hash algorithm name, public-key extraction, and signing callback; `turris_signing_key_get_dev()` extracts an associated device from `key->payload.data[1]`; `devm_turris_signing_key_create()` creates/registers the key.
- Dependencies: key management, types, device forward declaration.
- Integration role: bridges Linux keyrings with hardware-backed signing functionality for Turris devices.
- Risks: `turris_signing_key_get_dev()` depends on payload slot layout conventions not documented here; any subtype implementation must keep size fields coherent with callback behavior.
- Study notes: this header is very small but reveals a non-generic payload encoding convention.
