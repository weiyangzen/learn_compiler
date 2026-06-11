# Research: sources/bpf-next/fs/nfsd/nfsfh.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsfh.c`
- Purpose: core filehandle verification/composition logic. It translates opaque on-wire filehandles into exports and dentries, enforces access/security checks, composes reply filehandles, and manages pre/post-op attribute capture.
- Important symbols: `nfsd_set_fh_dentry()`, `__fh_verify()`, `fh_verify()`, `fh_verify_local()`, `fh_compose()`, `fh_update()`, `fh_getattr()`, `fh_put()`, and `nfsd4_change_attribute()`.
- Security/integrity: `nfsd_setuser_and_check_port()` enforces secure-port and user credential setup; `check_pseudo_root()` constrains v4 pseudoroot exports; `fh_append_mac()` / `fh_verify_mac()` optionally sign/verify filehandles with per-netns `fh_key` via siphash when `NFSEXP_SIGN_FH` is enabled.
- Export/fs decoding path: `nfsd_set_fh_dentry()` parses `knfsd_fh`, finds the export with `rqst_exp_find`, optionally overrides creds for `NOSUBTREECHECK`, verifies FH MAC, and calls `exportfs_decode_fh_raw`; stale/badhandle conditions are traced and normalized carefully.
- Filehandle composition: `set_version_and_fsid_type()` chooses handle format based on reference FH/export flags/UUID/device requirements; `_fh_update()` encodes per-file FIDs via `exportfs_encode_fh`; `mk_fsid`/`key_len` from `nfsfh.h` define layout.
- Attribute handling: `fh_getattr()` requests richer statx data for regular files and NFSv4 FHs; `fh_fill_pre_attrs`, `fh_fill_post_attrs`, `fh_fill_both_attrs` support v3 WCC and v4 change attribute reporting.
- Risks: correctness depends on subtle interactions between export flags (`NFSEXP_NOSUBTREECHECK`, `NFSEXP_V4ROOT`, `NFSEXP_SIGN_FH`), transport security, and filesystem export ops. The MAC covers raw FH bytes only after composition; size bookkeeping must remain exact.
- Study notes: this is the main bridge from protocol objects to VFS objects. Pair it with `nfsfh.h`, export lookup code, and VFS operation wrappers to trace any request from wire FH to actual inode access.
