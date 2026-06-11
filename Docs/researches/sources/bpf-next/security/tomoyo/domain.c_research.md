# Research: sources/bpf-next/security/tomoyo/domain.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/domain.c`
- Purpose: owns domain/namespace lifecycle, generic policy insertion for exception and domain ACLs, transition-control and aggregator directives, exec-time domain transition, and environment-variable screening during exec.
- Important symbols/config: globals `tomoyo_kernel_domain` and `tomoyo_domain_list`; generic mutators `tomoyo_update_policy()` / `tomoyo_update_domain()`; transition machinery (`tomoyo_write_transition_control()`, `tomoyo_transition_type()`, `tomoyo_assign_domain()`); exec path `tomoyo_find_next_domain()`.
- Dependencies: condition parsing from `condition.c`, string/group/name memory helpers, execute/env permission checks from `file.c`/`environ.c`, loader state (`tomoyo_policy_loaded`), kernel exec internals (`linux_binprm`, argument page scanning).
- Integration role: this is the runtime heart of TOMOYO’s domain model. `execve()` resolution flows through aggregators, execute ACL checks, optional transition preferences, transition-control policies, namespace rules, and automatic domain creation.
- Risks: domain creation and transition are concurrency-sensitive and depend on policy/profile readiness; namespace jumps are intentionally restricted for automatic transitions; failures in enforcing vs non-enforcing modes diverge sharply and can set sticky domain flags like `TOMOYO_DIF_TRANSITION_FAILED`.
- Study notes: follow `tomoyo_find_next_domain()` end-to-end; it touches most subsystem concepts. `tomoyo_environ()` is a separate post-transition exec scan that enforces `misc env` ACLs after the domain has already been chosen.
