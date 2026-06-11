# Research: sources/bpf-next/fs/ceph/crypto.h

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/crypto.h`
Public declarations and config-gated inline helpers for Ceph fscrypt support.

- Purpose: defines Ceph fscrypt constants, auth/header structures, filename conversion interface, page helpers, and no-op fallbacks when `CONFIG_FS_ENCRYPTION` is disabled.
- Important symbols/configuration:
  - Block geometry: `CEPH_FSCRYPT_BLOCK_SHIFT`, `CEPH_FSCRYPT_BLOCK_SIZE`, `CEPH_FSCRYPT_BLOCK_MASK`.
  - Wire structs: `struct ceph_fscrypt_truncate_size_header`, `struct ceph_fscrypt_auth`, `ceph_fscrypt_auth_len()`.
  - Filename buffer helpers: `ceph_fname_alloc_buffer`, `ceph_fname_free_buffer`, `ceph_encode_encrypted_dname`, `ceph_fname_to_usr`.
  - Range helpers: `ceph_fscrypt_blocks()`, `ceph_fscrypt_adjust_off_and_len()`.
  - Page helpers: decrypt/encrypt APIs plus `ceph_fscrypt_pagecache_page()` and `ceph_fscrypt_page_offset()`.
  - Name-length policy: `CEPH_NOHASH_NAME_MAX`.
- Dependencies visible here: `sha2`, `fscrypt`, `base64`, `struct ceph_sparse_extent`.
- Integration role: shared contract between metadata code, address-space I/O, and any caller that must adapt offsets or names for encrypted Ceph files.
- Risks / tricky points:
  - The header explicitly encodes the rule that wire I/O on encrypted files must be rounded to whole crypto blocks.
  - Behavior changes substantially by config: with fscrypt disabled, most helpers become pass-throughs or no-ops, and encrypted-parent creation is rejected with `-EOPNOTSUPP`.
  - `CEPH_NOHASH_NAME_MAX` is tuned around Ceph snapshot-name constraints and base64 expansion, so changing it affects ABI-visible filename formatting.
- Study notes: read this before `crypto.c` and the fscrypt branches in `addr.c`; it defines the block-alignment invariants that those implementations rely on.
