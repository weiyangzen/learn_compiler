# Research: sources/bpf-next/security/apparmor/task.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/apparmor/task.c`
Purpose: task-level AppArmor label operations plus ptrace and user-namespace permission checks.

Important symbols/configuration:
- Label mutation APIs: `aa_get_task_label`, `aa_replace_current_label`, `aa_set_current_onexec`, `aa_set_current_hat`, `aa_restore_previous_label`.
- Ptrace mediation: `aa_may_ptrace`, `profile_ptrace_perm`, `profile_tracer_perm`, `profile_tracee_perm`, `audit_ptrace_cb`.
- User namespace mediation: `aa_profile_ns_perm`, `audit_ns_cb`, `get_current_exe_path`.

Dependencies:
- Uses task credential replacement, AppArmor task context (`onexec`, `previous`, `token`, `nnp`), path formatting, label/rules lookup, capability fallback, and audit.

Integration role:
- Central runtime bridge between task credential changes and AppArmor policy, especially for hats, exec transitions, ptrace, and namespace create permissions.

Risks:
- Credential replacement paths must preserve label refs correctly under races with label replacement.
- `get_current_exe_path()` returns early on `aa_path_name()` failure without `fput()`/`path_put()` in visible code, which is a cleanup risk worth verifying.
- Ptrace mediation has dual behavior: explicit ptrace rules if present, capability fallback otherwise.

Study notes:
- Hat handling is stateful in `aa_task_ctx`; restore is token-gated and clears transition state.
- Namespace audit includes executable path capture, which adds useful forensic context but also another failure point.
