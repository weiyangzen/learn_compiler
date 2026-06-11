# Research: sources/bpf-next/include/linux/blk-crypto-profile.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk-crypto-profile.h`
Purpose: describes per-device inline-encryption capabilities and the driver-facing low-level ops for keyslot/hardware-wrapped-key management.

Important symbols/configuration: `struct blk_crypto_ll_ops` defines callback contracts for `keyslot_program`, `keyslot_evict`, and optional wrapped-key lifecycle methods (`derive_sw_secret`, `import_key`, `generate_key`, `prepare_key`). `struct blk_crypto_profile` combines public capability fields (`max_dun_bytes_supported`, `key_types_supported`, `modes_supported[]`, optional `dev`) with private keyslot-management state (`num_slots`, `lock`, idle-slot lists, key-to-slot hash table, `slots`). Exported helpers initialize, destroy, intersect, update, and query capabilities.

Dependencies: depends on `bio.h` and `blk-crypto.h`; uses device, rwsem, spinlock, waitqueue, hlist/list infrastructure through transitive includes.

Integration role: this is the central metadata object attached to block queues/devices for inline encryption. Storage drivers populate it; block-layer crypto code consumes it to arbitrate key reuse and capability negotiation.

Risks: comments make serialization and runtime PM expectations explicit: all ll_ops may sleep, are lock-serialized, and must not run on suspended devices. Drivers must distinguish “real keyslots” from layered/no-slot devices because callback semantics differ. Wrapped-key support is optional but must be internally consistent with `key_types_supported`.

Study notes: separate “public driver-init fields” from “private block-layer-managed fields”; that split is crucial when reading implementations.
