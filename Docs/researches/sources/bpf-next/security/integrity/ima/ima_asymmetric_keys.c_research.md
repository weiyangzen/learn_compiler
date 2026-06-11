# Research: sources/bpf-next/security/integrity/ima/ima_asymmetric_keys.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_asymmetric_keys.c`
- Measures asymmetric key payloads when keys are created or updated.
- `ima_post_key_create_or_update()` filters to `key_type_asymmetric`, rejects empty payloads, optionally queues keys for deferred handling, otherwise measures payload bytes with `process_buffer_measurement()`.
- The keyring name (`keyring->description`) is used both as the IMA event name and as `func_data` for `KEY_CHECK` policy matching.
- Integration role: hooks key-management activity into IMA’s policy-driven buffer measurement path, enabling measurement of `.builtin_trusted_keys`, `.ima`, and similar keyrings.
- Risk/study note: this path only measures, never appraises; behavior can change depending on whether custom policy has loaded yet and whether queued-key mode is active.
