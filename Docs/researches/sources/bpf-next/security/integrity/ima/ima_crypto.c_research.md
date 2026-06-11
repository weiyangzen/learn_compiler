# Research: sources/bpf-next/security/integrity/ima/ima_crypto.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_crypto.c`
- Provides hashing and TPM-bank crypto setup for file hashes, buffer hashes, template digests, and boot aggregate.
- Key init symbols are `ima_init_crypto()`, `ima_init_ima_crypto()`, `ima_alloc_tfm()`, and the global `ima_algo_array`, `ima_sha1_idx`, `ima_hash_algo_idx`, `ima_extra_slots`. The design supports TPM bank agility plus forced availability of SHA1 and the configured default hash.
- `ima_calc_file_hash()` rejects `O_DIRECT`, may reopen unreadable files read-only, and computes via `integrity_kernel_read()`. `ima_calc_field_array_hash()` hashes template serialization, including special handling for classic `ima` templates and canonical little-endian encoding.
- `ima_calc_boot_aggregate()` picks a suitable TPM bank, preferring the current IMA hash, then SHA256, then SHA1, and includes PCR 8-9 only for non-SHA1 aggregates.
- Risks/study notes: unknown TPM algorithms (`HASH_ALGO__LAST`) are carried using padded SHA1 digest semantics; boot aggregate failure returns `0` in one error branch after logging, so callers must read the contract rather than infer standard errno-only behavior.
