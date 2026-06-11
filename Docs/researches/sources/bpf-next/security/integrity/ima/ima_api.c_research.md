# Research: sources/bpf-next/security/integrity/ima/ima_api.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_api.c`
- Implements core template lifecycle and the public measurement-side helpers used by the main hook path.
- Key symbols: `ima_alloc_init_template()` allocates a flexible `ima_template_entry` and per-bank digests; `ima_store_template()` hashes template fields and hands the entry to the queue/TPM layer; `ima_add_violation()` emits zero-hash list entries for integrity violations.
- `ima_collect_measurement()` is the main hash collector: it tracks inode change state via `STATX_CHANGE_COOKIE` or `i_version`, supports fs-verity digests, handles buffer-vs-file hashing, caches the result in `iint->ima_hash`, and treats `O_DIRECT` specially.
- `ima_store_measurement()` guards against duplicate PCR storage unless a modsig forces an additional entry; `ima_audit_measurement()` writes `AUDIT_INTEGRITY_RULE`; `ima_d_path()` prefers absolute path but falls back safely to a copied filename.
- Risks/study notes: collection tolerates `-EBADF` and `-EINVAL` as “temporary/limited” failures in some paths, so callers must interpret return codes carefully; modsig collection is intentionally decoupled from ordinary file digest collection.
