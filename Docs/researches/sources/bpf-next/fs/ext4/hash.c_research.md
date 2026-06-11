# Research: sources/bpf-next/fs/ext4/hash.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/hash.c`
- Purpose: computes ext4 directory entry hashes for htree indexing, including legacy, half-MD4, TEA, siphash, and Unicode casefolded paths.
- Important symbols/configuration: `TEA_transform`, `half_md4_transform`, `dx_hack_hash_*`, `__ext4fs_dirhash`, `ext4fs_dirhash`; `CONFIG_UNICODE` enables casefolded hashing, and `DX_HASH_*` values select the algorithm.
- Dependencies: ext4 directory hash policy stored elsewhere, fscrypt for siphash on encrypted directories, Unicode normalization/casefold helpers, and ext4 warning/reporting.
- Integration role: used by indexed directories and also by inode allocation heuristics in `ialloc.c` for top-level directory placement. The function supports both plain names and transformed casefolded names.
- Risks: hash algorithm choice is on-disk compatibility-sensitive. Siphash requires an encryption key; without it the function warns and fails. Casefold buffer allocation uses `PATH_MAX`, so callers must tolerate `-ENOMEM` and invalid normalization fallback.
- Study notes: `__ext4fs_dirhash` contains the algorithm core; `ext4fs_dirhash` is mainly a Unicode/casefold wrapper. The code intentionally clears the low bit of the major hash and avoids the EOF sentinel collision.
