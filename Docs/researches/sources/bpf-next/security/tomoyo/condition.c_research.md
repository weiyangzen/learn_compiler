# Research: sources/bpf-next/security/tomoyo/condition.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/condition.c`
- Purpose: parses textual condition clauses into packed `struct tomoyo_condition` objects and evaluates them against runtime request state, inode metadata, argv/envp, and exec realpath/symlink data.
- Important symbols/config: global `tomoyo_condition_list`; parsing helpers (`tomoyo_parse_argv()`, `tomoyo_parse_envp()`, `tomoyo_get_transit_preference()`, `tomoyo_get_condition()`); evaluation helpers (`tomoyo_scan_bprm()`, `tomoyo_scan_exec_realpath()`, `tomoyo_condition()`).
- Dependencies: `common.h` structures/enums, string canonicalization/name storage, numeric/name/group parsers, `tomoyo_dump_page()` from `domain.c`, VFS inode metadata, and policy-lock based dedup via `tomoyo_commit_condition()`.
- Integration role: attaches optional conditions to domain ACLs through `tomoyo_update_domain()` and later decides whether an otherwise matching ACL actually grants access.
- Risks: `tomoyo_get_condition()` does a two-pass parse that temporarily overwrites delimiters in the caller buffer and reconstructs them; the packed trailing-object layout is manually traversed in both parse and free paths; condition evaluation mixes range semantics and bitmask semantics, so enum misuse can silently change meaning.
- Study notes: understand the dry-run/allocate/rerun structure in `tomoyo_get_condition()`; then compare the memory walk in `tomoyo_condition()` with `tomoyo_del_condition()` in `gc.c` to confirm layout symmetry.
