# Research: sources/bpf-next/security/tomoyo/environ.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/environ.c`
- Purpose: implements `misc env` domain ACL parsing and enforcement for environment-variable names.
- Important symbols/config: matcher `tomoyo_check_env_acl()`, audit path `tomoyo_audit_env_log()`, public permission check `tomoyo_env_perm()`, writer `tomoyo_write_env()`, and dispatcher `tomoyo_write_misc()`.
- Dependencies: generic ACL traversal via `tomoyo_check_acl()`, supervisor/audit via `tomoyo_supervisor()`, pattern matching via `tomoyo_path_matches_pattern()`, and domain update infrastructure via `tomoyo_update_domain()`.
- Integration role: used from `domain.c:tomoyo_environ()` during exec-time environment scanning; also participates in domain policy text parsing through `misc` directives.
- Risks: only variable names are enforced here, not values; malformed names containing `=` are rejected during policy write; retry behavior comes from the supervisor loop in `tomoyo_env_perm()`.
- Study notes: this file is small and representative of TOMOYO’s standard pattern: ACL-specific match function + audit formatter + public permission wrapper + policy writer.
