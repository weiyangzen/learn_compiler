# Research: sources/bpf-next/security/integrity/ima/ima.h

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima.h`
- Central internal header for IMA types, flags, globals, and cross-file APIs.
- Important data structures are `ima_event_data`, `ima_template_field`, `ima_template_desc`, `ima_template_entry`, `ima_queue_entry`, `ima_iint_cache`, and `ima_h_table`. `ima_iint_cache` is the per-inode state carrier for collected hash, appraisal statuses, PCR tracking, and atomic flags.
- Important global state includes `ima_policy_flag`, `ima_hash_algo`, `ima_tpm_chip`, `ima_algo_array`, `ima_measurements`, `ima_htable`, and `ima_canonical_fmt`.
- Integration role: encodes the contract among policy evaluation, measurement collection, template serialization, queueing, TPM extension, appraisal, key measurement, and LSM hooks.
- Risks/study notes: many behaviors are encoded as bitfields (`IMA_*` flags and submasks), so reading call sites requires tracking both “requested action” and “done/cache state”; `measured_pcrs` is bit-based, so PCR indices must stay within the storage width.
