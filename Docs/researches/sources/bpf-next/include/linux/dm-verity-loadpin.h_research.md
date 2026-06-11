# Research: sources/bpf-next/include/linux/dm-verity-loadpin.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-verity-loadpin.h`
Purpose: small bridge between dm-verity trust information and the LoadPin security mechanism.

Important symbols: global list `dm_verity_loadpin_trusted_root_digests`, variable-sized `struct dm_verity_loadpin_trusted_root_digest`, and `dm_verity_loadpin_is_bdev_trusted()`. Dependencies are list management and `struct block_device`.

Integration role: security code can check whether a block device is trusted based on dm-verity-root digest tracking. Risk is config gating: when `CONFIG_SECURITY_LOADPIN_VERITY` is off, trust checks hard-return `false`.

Study notes: the list is externally visible, so other code can inspect or populate trusted root digests without needing structure internals beyond `len` and `data[]`.
