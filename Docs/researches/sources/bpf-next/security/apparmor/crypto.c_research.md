# Research: sources/bpf-next/security/apparmor/crypto.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/crypto.c`
Purpose: provides SHA-256 hashing for loaded policy blobs and profiles.

Important symbols/configuration: `aa_hash_size()` returns `SHA256_DIGEST_SIZE`; `aa_calc_hash()` hashes arbitrary buffers; `aa_calc_profile_hash()` prepends the little-endian ABI version before hashing policy payload; all behavior is gated by `aa_g_hash_policy` and `CONFIG_SECURITY_APPARMOR_HASH`.

Dependencies/integration: used by policy load/export code and filesystem hash display paths.

Risks: callers own returned heap buffers; hash generation silently no-ops when hashing is disabled, so consumers must tolerate missing hashes.

Study notes: the profile hash covers version plus raw policy bytes, not just parsed rule state.
