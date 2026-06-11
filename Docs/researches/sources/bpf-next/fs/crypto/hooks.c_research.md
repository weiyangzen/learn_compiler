# Research: sources/bpf-next/fs/crypto/hooks.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/hooks.c`
- Purpose: VFS-facing fscrypt hooks for open, lookup, link, rename, setattr, setflags, readdir, and encrypted symlink handling.
- Important entry points: `fscrypt_file_open()`, `__fscrypt_prepare_link()`, `__fscrypt_prepare_rename()`, `__fscrypt_prepare_lookup()`, `fscrypt_prepare_lookup_partial()`, `fscrypt_prepare_symlink()`, `__fscrypt_encrypt_symlink()`, `fscrypt_get_symlink()`, `fscrypt_symlink_getattr()`.
- Behavior: enforces “same encryption policy within encrypted tree” via `fscrypt_has_permitted_context()`, sets dentry no-key state, requires keys when operations need plaintext access, and implements encrypted symlink size calculation, encryption, decryption/no-key presentation, and `i_link` caching.
- Dependencies: `fscrypt_require_key`, filename helpers (`fscrypt_setup_filename`, `fscrypt_fname_encrypt`, `fscrypt_fname_disk_to_usr`), inode policy/key state, VFS dentry/inode operations.
- Integration role: this is the operational boundary where fscrypt policy/key semantics are turned into concrete permission checks and pathname/symlink transformations visible to higher-level filesystems.
- Risks/study notes: symlink code has several historical format quirks (`len` prefix, counted NUL terminator). `fscrypt_get_symlink()` deliberately tolerates absent keys by presenting encoded names, so callers must not assume plaintext. `fscrypt_prepare_setflags()` only derives dirhash keys for v2 policies.
