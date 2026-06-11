# Research: sources/bpf-next/security/apparmor/include/domain.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/domain.h`
Purpose: public interface for exec transitions and user-driven domain changes.

Important symbols/configuration: flag bits `AA_CHANGE_TEST`, `AA_CHANGE_ONEXEC`, `AA_CHANGE_STACK`; prototypes for `apparmor_bprm_creds_for_exec()`, `aa_change_hat()`, `aa_change_profile()`, and `x_table_lookup()`.

Dependencies/integration: consumed by procattr/task control paths and policy enforcement hooks.

Risks: the flag combinations are semantically significant, especially `ONEXEC` plus `STACK`.

Study notes: small header, but it exposes the main transition ABI inside the subsystem.
