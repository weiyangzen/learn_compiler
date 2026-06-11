# Research: sources/bpf-next/security/tomoyo/util.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/tomoyo/util.c`
Holds TOMOYO shared utilities for parsing policy text, validating names/patterns, hashing path info, profile-mode lookup, and quota accounting. Important symbols include `tomoyo_permstr`, token/union parsers, `tomoyo_correct_*` validators, path-pattern matching engine (`tomoyo_file_matches_pattern*`, `tomoyo_path_matches_pattern*`), `tomoyo_fill_path_info`, `tomoyo_get_mode`, `tomoyo_init_request_info`, and `tomoyo_domain_quota_is_ok`. Dependencies are TOMOYO core structs/lists/profiles plus kernel string/time/hash helpers; integration role is “policy language runtime” used across file/network/task subsystems. Risks/study notes: matching semantics are nontrivial (`\*`, `\@`, `\-`, `/\{...\}/`), some ACL-perm reads intentionally race under SRCU for quota estimation, and normalization/validation rules materially define policy syntax.
