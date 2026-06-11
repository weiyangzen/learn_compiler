# Research: sources/bpf-next/fs/ceph/crypto.c

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/crypto.c`
Ceph’s fscrypt integration layer for inode contexts, encrypted filenames, and page/block encryption helpers.

- Purpose: bridges Linux fscrypt APIs with Ceph-specific wire formats and naming rules, including snapshot-name special handling.
- Important symbols:
  - Fscrypt ops/context: `ceph_crypt_get_context`, `ceph_crypt_set_context`, `ceph_fscrypt_ops`, `ceph_fscrypt_set_ops`, `ceph_fscrypt_prepare_context`, `ceph_fscrypt_as_ctx_to_req`.
  - Encrypted names: `parse_longname`, `ceph_encode_encrypted_dname`, `ceph_fname_to_usr`, `ceph_fscrypt_prepare_readdir`.
  - Data encryption helpers: `ceph_fscrypt_decrypt_block_inplace`, `ceph_fscrypt_encrypt_block_inplace`, `ceph_fscrypt_decrypt_pages`, `ceph_fscrypt_decrypt_extents`, `ceph_fscrypt_encrypt_pages`.
- Dependencies visible here: Linux `fscrypt` APIs, base64 helpers, SHA-256, Ceph inode/fs structures, snapshot dir naming conventions, `__ceph_setattr`.
- Integration role: used by both metadata and data paths. `addr.c` calls the page/extents helpers for encrypted read/write I/O; dentry/caps code uses encrypted-name handling and fscrypt-auth fields.
- Risks / tricky points:
  - Snapshot directory names beginning with `_` use a Ceph-specific synthetic format `_<SNAPNAME>_<INO>` and require inode lookup/parsing before encrypt/decrypt.
  - Long encrypted names are truncated by hashing the ciphertext tail before base64 encoding; callers need the full ciphertext elsewhere if exact round-tripping is required.
  - Context setters copy fscrypt auth into Ceph-specific structures and persist it via setattr; length/version mismatches return buffer/format errors.
  - Page crypto helpers only operate on full crypto blocks; partial-tail behavior is intentionally ignored/masked.
- Study notes:
  - `ceph_fname_to_usr()` is the clearest read-side path: choose snapshot inode if needed, ensure readdir crypto state, optionally keep raw MDS name on nokey, else base64-decode and hand to fscrypt.
  - `ceph_fscrypt_prepare_readdir()` can mark a directory non-complete if a key becomes available during readdir prep, which directly affects directory cache validity.
