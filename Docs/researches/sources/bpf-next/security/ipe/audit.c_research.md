# Research: sources/bpf-next/security/ipe/audit.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/audit.c`
- Purpose: emits IPE-specific audit records for rule matches, policy load/activation, and enforcement-mode changes.
- Important symbols: lookup tables `audit_op_names`, `audit_hook_names`, `audit_prop_names`; `ipe_audit_match()`, `ipe_audit_policy_load()`, `ipe_audit_policy_activation()`, `ipe_audit_enforce()`; `audit_rule()` pretty-prints a matched rule approximation.
- Dependencies/config: uses kernel audit APIs, SHA-256 over `p->pkcs7`, and IPE policy/eval/digest structures.
- Integration role: main observability path for policy decisions and control-plane changes.
- Risks/study notes: policy digest auditing hashes only `pkcs7` content, so unsigned policies need special handling and are emitted with `?`; audit strings are ABI-like for log consumers.
