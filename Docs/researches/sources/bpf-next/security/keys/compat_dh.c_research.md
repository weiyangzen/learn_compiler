# Research: sources/bpf-next/security/keys/compat_dh.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/compat_dh.c`
- Purpose: compat-layer adapter for DH/KDF keyctl parameters.
- Important symbols: `compat_keyctl_dh_compute()` copies `compat_keyctl_kdf_params`, expands pointer fields with `compat_ptr()`, and forwards to `__keyctl_dh_compute()`.
- Dependencies/config: `internal.h` and `copy_from_user()`.
- Integration role: special-case ABI translation for DH/KDF operations that contain embedded pointers.
- Risks/study notes: if no KDF is provided, it bypasses structure translation entirely; spare bytes are copied through and later validated by core DH code.
