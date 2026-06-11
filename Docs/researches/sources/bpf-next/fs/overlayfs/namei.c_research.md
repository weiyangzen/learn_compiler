# Research: sources/bpf-next/fs/overlayfs/namei.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/namei.c`
Purpose: overlayfs pathname lookup, origin/index file-handle verification, redirect/metacopy resolution, and construction of overlay dentries/inodes during lookup.

- Important symbols:
  - `struct ovl_lookup_data` carries mutable lookup state across layers: current `name`, redirect strings, `metacopy`, `opaque`, `xwhiteouts`, `stop`, and whether redirects are absolute.
  - `ovl_check_fb_len()`, `ovl_get_fh()`, `ovl_decode_real_fh()`, `ovl_check_origin_fh()` implement overlay file-handle validation/decoding for origin and index xattrs.
  - `ovl_lookup_single()` and `ovl_lookup_layer()` perform per-component lookup, detect whiteouts, opaque dirs, metacopy markers, redirect xattrs, trap inodes, and casefold mismatches.
  - `ovl_lookup_layers()` is the main merge algorithm: probes upper first, then lower layers, tracks verified origin/index, handles absolute redirects into root, deferred lowerdata lookup, and inode creation via `ovl_get_inode()`.
  - `ovl_verify_index()`, `ovl_lookup_index()`, `ovl_index_upper()` validate and resolve index directory entries used for NFS export / hardlink consistency.
  - `ovl_verify_lowerdata()` lazily resolves data-only lower layers and optionally validates fs-verity digests.
- Configuration-sensitive behavior:
  - Redirect following is gated by `ovl_redirect_follow(ofs)`.
  - Metacopy resolution is rejected when `config.metacopy` is off.
  - Index/origin verification paths depend on `config.index`, `config.nfs_export`, `config.uuid`, `numdatalayer`, and `verity_mode`.
  - Casefold consistency is enforced against `ofs->casefold`.
- Dependencies:
  - Heavy use of helpers from `overlayfs.h`/`util.c`: xattr accessors, `ovl_path_is_whiteout()`, `ovl_check_metacopy_xattr()`, `ovl_get_redirect_xattr()`, `ovl_get_inode()`, `ovl_dentry_*` flag helpers, `ovl_validate_verity()`.
  - Uses VFS/exportfs primitives: `lookup_one_unlocked()`, `exportfs_decode_fh()`, `vfs_path_lookup()`, `d_splice_alias()`.
- Integration role:
  - Core of overlay object discovery. It bridges mount-time layer metadata with runtime dentries and determines whether a path resolves to upper data, lower data, a merged directory, or a stale/orphaned index entry.
- Risks:
  - Redirect/metacopy semantics are security-sensitive; the code explicitly warns that following them can bypass lower permission checks if upper is untrusted.
  - Absolute redirects and lazy lowerdata create complex control flow; bugs here could mis-resolve data or stale origins.
  - Index/origin verification has many “best effort” fallbacks (`-ESTALE` often downgraded), so correctness depends on feature combinations.
  - Concurrency is subtle around lazy lowerdata publication and dentry/inode flags.
- Study notes:
  - Trace `ovl_lookup()` -> `ovl_lookup_layers()` first; most other functions support that path.
  - Keep three concepts separate: path lookup result, origin fh verification, and data-only lowerdata resolution.
  - Watch how `d->metacopy`, `d->redirect`, and `ctx->origin_path/index` interact; they drive whether the final inode points to upper, lower metadata, or separate lower data.
