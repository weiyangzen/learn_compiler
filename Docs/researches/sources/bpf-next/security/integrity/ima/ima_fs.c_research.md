# Research: sources/bpf-next/security/integrity/ima/ima_fs.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_fs.c`
- Exposes IMA state and policy control through `securityfs`.
- Important user-facing files are binary/ascii runtime measurement lists per TPM/hash bank, legacy symlinks to SHA1 views, `runtime_measurements_count`, `violations`, and `policy`.
- Key runtime functions: `ima_measurements_show()` and `ima_ascii_measurements_show()` serialize list entries; `ima_write_policy()` accepts either inline rules or an absolute path to a policy file; `ima_release_policy()` validates and commits or discards pending policy updates.
- Integration role: this is the administrative surface for attestation consumers and policy management. It depends on `ima_measurements`, `ima_htable`, the template layer, and the policy parser.
- Risks/study notes: writes are single-shot per open and serialized via `ima_write_mutex` plus `IMA_FS_BUSY`; policy file semantics differ with `CONFIG_IMA_WRITE_POLICY`/`CONFIG_IMA_READ_POLICY`; measurement list iteration assumes append-only growth and uses RCU patterns accordingly.
