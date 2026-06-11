# Research: sources/bpf-next/security/tomoyo/group.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/group.c`
- Purpose: manages path/number/address group membership updates and group-based matching during ACL evaluation.
- Important symbols/config: duplicate checks (`tomoyo_same_*_group`), writer `tomoyo_write_group()`, and public match helpers `tomoyo_path_matches_group()`, `tomoyo_number_matches_group()`, `tomoyo_address_matches_group()`.
- Dependencies: group allocation/refcounting from `memory.c:tomoyo_get_group()`, parsers for number/address unions, pattern matching for path groups, and generic exception-policy insertion via `tomoyo_update_policy()`.
- Integration role: group indirection is used across file/network/condition policies to share reusable sets of names, numeric ranges, or addresses.
- Risks: number/address group matching is overlap/range based, not exact-membership based; writer forbids nested group references by rejecting `@...` for number/address members; correctness assumes group refcounts are maintained across all ACL users.
- Study notes: when a policy field allows `@group`, the actual resolution usually happens through helpers in this file or through union helpers that call into it.
