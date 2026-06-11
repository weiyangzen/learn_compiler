# Research: sources/bpf-next/drivers/platform/cznic/turris-signing-key.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-signing-key.c`
- Purpose: generic helper module implementing a custom Linux key type and keyring for device-backed Turris signing keys.
- Important symbols: `turris_signing_key_type` supplies instantiate/describe/read/asym query/sign ops; `devm_turris_signing_key_create()` creates a key in `.turris-signing-keys`, stores `dev` in payload, and installs a devm cleanup action.
- Dependencies/config: kernel keyring APIs, asymmetric key query/sign hooks, public helper API in `linux/turris-signing-key.h`.
- Integration role: reusable infrastructure consumed by device-specific drivers like the Omnia MCU keyctl module.
- Risks: subtype pointer is stored as the key payload via `rcu_assign_keypointer`; permissions are broad for read/search/view but deny setattr; sign path only supports raw encoding and the subtype-declared hash algorithm.
- Study notes: this file separates generic keyctl plumbing from device-specific crypto transport.
