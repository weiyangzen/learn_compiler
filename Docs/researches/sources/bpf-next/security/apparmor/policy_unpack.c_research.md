# Research: sources/bpf-next/security/apparmor/policy_unpack.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/policy_unpack.c`
Purpose: deserializes AppArmor’s packed userspace policy format into in-kernel `aa_profile`, `aa_policydb`, `aa_loaddata`, and related tables, then validates and optionally hashes/compresses the raw binary.

Important symbols/configuration:
- Low-level stream walkers: `aa_inbounds`, `aa_unpack_u16_chunk`, `aa_unpack_X`, `aa_unpack_nameX`, `aa_unpack_u32/u64/blob/str/strdup/array`.
- Higher-level decoders: `unpack_pdb`, `unpack_profile`, `unpack_tags`, `unpack_strs_table`, `unpack_rlimits`, `unpack_secmark`, `unpack_xattrs`.
- Validation: `verify_header`, `verify_tags`, `verify_dfa_accept_index`, `verify_perm`, `verify_perms`, `verify_profile`.
- Load-data lifecycle: `aa_loaddata_alloc`, `aa_rawdata_eq`, `aa_loaddata_kref`, `aa_ploaddata_kref`, `compress_loaddata`.
- Behavior is gated by globals like `aa_g_hash_policy`, `aa_g_export_binary`, `aa_g_rawdata_compression_level`, `aa_g_paranoid_load`; zstd compression is compiled under `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`.

Dependencies:
- Uses AppArmor internals from `policy.h`, `match.h`, `policy_compat.h`, `file.h`, `signal.h`, audit helpers, DFA unpacking, hash calculation, and filesystem rawdata export hooks.
- Relies on kernel allocators, workqueues, rhashtable, little-endian unaligned helpers, and zstd.

Integration role:
- `aa_unpack()` is the entry point for loading one or more profiles from a binary blob; it verifies headers, decodes each profile, verifies final consistency, computes per-profile/rawdata hashes, and optionally compresses exported rawdata.
- Error handling is tightly integrated with AppArmor audit via `audit_iface()` and position-aware offsets.

Risks:
- Parser correctness depends on careful rollback of `e->pos`; malformed inputs can trigger many partial-parse paths.
- Policy compatibility is split across unpack and `aa_compat_map_*` fixups, so behavior depends on stream version and missing tables.
- A notable dereference risk is in `unpack_pdb()`: `if (pdb->perms && !pdb->dfa->tables[YYTD_ID_ACCEPT2])` assumes `pdb->dfa` exists after optional-DFA handling.
- Tag/string-table verification is nontrivial; off-by-one mistakes or version skew would break policy loading.

Study notes:
- Read this as layered parsing: byte primitives -> typed fields -> structured tables -> profile assembly -> post-parse validation.
- Watch optional sections carefully (`tags`, `perms`, `policydb`, `data`, `caps64`, `capsx`); absence is often valid and mapped to defaults/null objects.
