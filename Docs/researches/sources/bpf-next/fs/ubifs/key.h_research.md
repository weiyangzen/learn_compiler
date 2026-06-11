# Research: sources/bpf-next/fs/ubifs/key.h

Source group: `group-003676-7843697aa273`
Grouped report: `Docs/researches/groups/group-003676-7843697aa273_research.md`

## `sources/bpf-next/fs/ubifs/key.h`
- Purpose: defines UBIFS key encoding and the inline helpers used throughout lookup, indexing, directory hashing, and replay code.
- Important symbols/config: the current scheme is `UBIFS_SIMPLE_KEY_FMT`: 64-bit keys with inode number in the upper 32 bits and a packed type-plus-hash/block field in the lower 32 bits. `key_mask_hash()` reserves hash values `0`, `1`, and `2` for `"."`, `".."`, and end-of-readdir.
- Core helpers: constructors for inode/data/dentry/xattr/truncation keys (`ino_key_init`, `data_key_init`, `dent_key_init`, `xent_key_init`, `trun_key_init`), flash/in-memory conversion (`key_read`, `key_write`, `key_write_idx`), inspectors (`key_type`, `key_inum`, `key_hash`, `key_block`), and comparison primitives (`keys_cmp`, `keys_eq`).
- Dependencies: relies on constants/macros from `ubifs.h` and `fscrypt_name` accessors for hashed names. `c->key_hash` is the pluggable hash function pointer even though only one key format is currently supported.
- Integration role: all TNC, journal, GC, and directory-entry code depends on these helpers for consistent key materialization. The separation between in-memory and on-flash forms is especially important for endian correctness and fixed-width index storage.
- Risks/study notes: this header is deceptively foundational. Any mismatch in packing, masking, or flash conversion breaks lookup ordering or replay correctness. The comments explicitly note future extensibility, but much code currently assumes the simple format’s 64-bit semantics and ordering.
