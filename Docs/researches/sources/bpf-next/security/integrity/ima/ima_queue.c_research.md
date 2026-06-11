# Research: sources/bpf-next/security/integrity/ima/ima_queue.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_queue.c`
- Owns the append-only measurement list, duplicate-digest hash table, PCR extension, and aggregate binary runtime size accounting.
- Key symbols: global `ima_measurements`, `ima_htable`, precomputed all-`0xff` `digests` for violation PCR invalidation, and `binary_runtime_size`.
- `ima_add_template_entry()` serializes measurement insertion under `ima_extend_list_mutex`, optionally rejects duplicates using the hash table, appends the entry, updates size counters, and extends the TPM PCR. `ima_restore_measurement_entry()` appends restored entries without PCR extension.
- Integration role: this is the persistence/attestation core behind every measurement event and the source of `runtime_measurements_count`/`violations`.
- Risks/study notes: measurement suspension during reboot prevents late appends once TPM shutdown prep begins; duplicate suppression is bypassable via `CONFIG_IMA_DISABLE_HTABLE`, which changes semantics and memory growth.
