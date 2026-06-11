# Research: sources/bpf-next/security/integrity/ima/ima_appraise.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_appraise.c`
- Implements appraisal-side logic: boot parameter parsing, xattr interpretation, signature/hash verification, metadata change hooks, and xattr update/reset behavior.
- Important symbols: `ima_appraise_parse_cmdline()`, `is_ima_appraise_enabled()`, `ima_must_appraise()`, `ima_get_hash_algo()`, `ima_read_xattr()`, `ima_appraise_measurement()`, and `ima_update_xattr()`.
- Verification flow combines EVM validation of `security.ima`, then either raw hash comparison (`IMA_XATTR_DIGEST*`), IMA signature verification (`EVM_IMA_XATTR_DIGSIG`, `IMA_VERITY_DIGSIG`), or optional appended modsig verification. Cache status is stored per hook type via `ima_set_cache_status()` and `ima_cache_flags()`.
- Integration role: installs appraisal-related LSM hooks for xattr/ACL/setattr mutation and feeds results back into `ima_iint_cache` so later opens/mmap/exec paths know whether to re-appraise.
- Risks/study notes: secure boot can override `ima_appraise=` runtime attempts; fix mode may rewrite `security.ima` for unhasigned hashes but intentionally will not replace digital signatures; unverifiable-signature handling is sensitive to superblock flags and policy bits.
