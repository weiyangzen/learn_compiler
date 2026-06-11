# Research: sources/bpf-next/security/integrity/ima/ima_policy.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_policy.c`
- Implements default policy construction, runtime policy parsing, policy matching, LSM-rule refresh, and policy rendering.
- Important structures are `ima_rule_entry` and `ima_rule_opt_list`; important globals are `ima_policy_flag`, `ima_setxattr_allowed_hash_algorithms`, `ima_default_rules`, `ima_policy_rules`, `ima_temp_rules`, and the RCU pointer `ima_rules`.
- Boot-time defaults are assembled from built-in rule arrays (`dont_measure_rules`, default/original TCB measurement rules, appraise rules, secure boot rules, build-time appraisal rules, critical-data rules, architecture rules). Runtime updates parse textual policies via `ima_parse_rule()` / `ima_parse_add_rule()` and commit them with `ima_update_policy()`.
- `ima_match_policy()` is the main decision engine, matching func/mask/fs/user/group/LSM/template/PCR/hash-allowlist conditions and returning an action bitmask plus non-action flags. `ima_update_policy_flags()` derives fast-path global flags and the setxattr hash-allowlist.
- Risks/study notes: rule order matters and later rules do not necessarily override earlier matches because matching consumes an action mask progressively; `SETXATTR_CHECK` is intentionally restricted to a single active hash-allowlist policy for performance reasons; LSM-backed rules can go stale and are rebuilt on `LSM_POLICY_CHANGE`.
