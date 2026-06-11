# Research: sources/bpf-next/fs/crypto/policy.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/policy.c`
- Purpose: policy comparison, validation, context<->policy conversion, ioctls for set/get policy/nonce, inheritance checks, and test-dummy mount-option parsing.
- Important symbols: `fscrypt_policies_equal()`, `fscrypt_policy_to_key_spec()`, `fscrypt_supported_policy()`, `fscrypt_policy_from_context()`, `fscrypt_ioctl_set_policy()`, `fscrypt_ioctl_get_policy*()`, `fscrypt_has_permitted_context()`, `fscrypt_policy_to_inherit()`, `fscrypt_set_context()`, `fscrypt_parse_test_dummy_encryption()`.
- Validation logic: splits v1/v2 mode compatibility, restricts allowed flags, enforces mutual exclusion of `DIRECT_KEY` and `IV_INO_LBLK_*`, validates sub-block DUs, and checks fs capabilities such as stable/32-bit inode numbering for IV-inode policies.
- Context handling: `fscrypt_new_context()` serializes v1/v2 policies plus nonce into on-disk context structs; `fscrypt_policy_from_context()` reverses that after size/version checks.
- Policy setting: only on empty directories, after ownership/write checks; v2 requires `fscrypt_verify_key_added()`, while v1 emits a deprecation warning.
- Dependencies: `fscrypt_private.h` helpers, VFS mount/inode ops, keyring verification, filesystem callbacks `get_context/set_context/empty_dir/get_dummy_policy/has_stable_inodes`.
- Integration role: authoritative policy semantics layer used by both inode-unlock paths and VFS operations enforcing tree consistency.
- Risks/study notes: `fscrypt_supported_policy()` does not prove runtime Crypto API availability; that failure can still occur later in key setup. `fscrypt_has_permitted_context()` intentionally allows both sides having unrecognized policy only to preserve deletion capability.
