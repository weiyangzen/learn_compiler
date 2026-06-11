# Research: sources/bpf-next/security/apparmor/policy_compat.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/policy_compat.c`
- Purpose: compatibility translation from older serialized policy/DFA permission encodings into current internal permission tables.
- Important symbols: `dfa_map_xindex`, `map_old_perms`, `compute_fperms`, `compute_perms`, `remap_dfa_accept`, `aa_compat_map_xmatch`, `aa_compat_map_policy`, `aa_compat_map_file`.
- Binary/tooling relevance: rewrites meaning of accept-table bits from older policy formats, populates modern `aa_perms` arrays, and repurposes DFA accept entries into table indices.
- Dependencies: internal DFA table accessors from `match.h`, permission bit constants from policy unpack headers.
- Integration role: sits in the policy load pipeline after DFA unpack and before runtime matching, ensuring older userspace compiler outputs can still drive modern mediation code.
- Risks: version-dependent bit mapping is dense and historically layered; wrong conversions would silently authorize or deny incorrect operations. The file/documented split between file-policy, xmatch-policy, and generic policy compatibility is important.
- Study notes: the key concept is “old accept tables embedded permissions; new runtime expects accept tables to index permission arrays.” `remap_dfa_accept()` finalizes that shift.
