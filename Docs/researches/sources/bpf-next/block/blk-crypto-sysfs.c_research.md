# Research: sources/bpf-next/block/blk-crypto-sysfs.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-crypto-sysfs.c`
- Purpose: exposes queue crypto capabilities under `/sys/block/<disk>/queue/crypto/`.
- Important symbols/config: `struct blk_crypto_kobj`, `struct blk_crypto_attr`, fixed attrs (`hw_wrapped_keys`, `max_dun_bits`, `num_keyslots`, `raw_keys`), dynamic per-mode attrs populated in `blk_crypto_sysfs_init()`, register/unregister functions.
- Dependencies: `blk_crypto_profile` contents, kobject/sysfs infrastructure, `blk_crypto_modes[]` names for dynamic mode files.
- Integration role: read-only introspection layer for userspace to discover device encryption capabilities and supported modes/data-unit masks.
- Risks: visibility is capability-driven, so missing files are meaningful; mode attributes rely on `BLK_ENCRYPTION_MODE_INVALID == 0` and boot-time setup of the attribute array.
- Study notes: the per-mode subtree reports bitmasks, not prose; tie its values back to `profile->modes_supported[]` and `data_unit_size` support encoding.
