# Research: sources/bpf-next/fs/f2fs/hash.c

Source group: `group-003579-0c47a0521be8`
Grouped report: `Docs/researches/groups/group-003579-0c47a0521be8_research.md`

## `sources/bpf-next/fs/f2fs/hash.c`
- Purpose: filename hashing for F2FS directories.
- Important symbols: `TEA_transform()`, `str2hashbuf()`, and `TEA_hash_name()` implement the legacy TEA-based hash; `f2fs_hash_filename()` is the exported entry point and chooses between raw bytes, casefolded names, and fscrypt siphash for encrypted casefolded directories.
- Configuration and dependencies: Unicode-aware behavior is compiled under `CONFIG_UNICODE`; casefolding depends on `IS_CASEFOLDED(dir)`; encrypted-directory hashing uses `fscrypt_fname_siphash()`. The code also explicitly special-cases `"."` and `".."`.
- Integration role: supplies stable directory-entry hashes used by lookup/insertion logic elsewhere in F2FS. The function operates on `struct f2fs_filename`, which carries on-disk, user, and casefolded names.
- Risks: correctness depends on picking the right name representation. The encrypted+casefolded fallback to `usr_fname` rather than ciphertext is easy to miss but critical. Hash behavior is intentionally different for dot entries and for invalid-Unicode casefolded inputs.
- Study notes: this file is self-contained. The key thing to understand is the policy in `f2fs_hash_filename()`, not the TEA math itself.
