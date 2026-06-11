# Research: sources/bpf-next/security/apparmor/domain.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/domain.c`
Purpose: handles profile attachment, exec-time domain transitions, `change_hat`, `change_profile`, and `onexec` semantics.

Important symbols/configuration: `find_attach()` selects best unconfined attachment by path specificity and xattr matches; `x_table_lookup()` and `x_to_label()` resolve transition table indices and fallbacks (`ix`, `ux`, stacking); `apparmor_bprm_creds_for_exec()` is the main exec hook; `aa_change_hat()` and `aa_change_profile()` implement self-directed transitions.

Dependencies/integration: depends on file/path matching, xattr lookup, label construction macros, namespace visibility, ptrace mediation, no-new-privs tracking in `aa_task_ctx`, and audit helpers.

Risks: this is one of the most subtle files: transition resolution combines DFA results, namespace visibility, stacking, fallback modes, learning/null profiles, and ptrace/nnp restrictions; `next_name()` is a stub returning `NULL`, so table-driven multi-name iteration is either incomplete here or intentionally deferred elsewhere.

Study notes: follow the exec path in order: `apparmor_bprm_creds_for_exec()` -> `handle_onexec()` or `profile_transition()` -> `x_to_label()`/`find_attach()`; `change_profile_perms()` and the label-building macros in `lib.h` are central to compound-label behavior.
