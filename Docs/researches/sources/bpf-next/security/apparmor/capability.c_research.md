# Research: sources/bpf-next/security/apparmor/capability.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/capability.c`
Purpose: mediates Linux capability use against AppArmor policy, including audit caching and legacy/new policy encodings.

Important symbols/configuration: `aa_sfs_entry_caps[]` publishes capability feature flags; `profile_capable()` prefers DFA-based policy mediation when `AA_CLASS_CAP` is present, otherwise falls back to bitmap rules; `audit_caps()` deduplicates repeated capability audit events per CPU for 1 second.

Dependencies/integration: uses `capability_names.h`, profile rulesets, `aa_check_perms()`, `aa_audit()`, and task creds. `aa_capable()` is the label-wide entry point; `aa_profile_capget()` projects policy into a `kernel_cap_t`.

Risks: per-CPU audit cache stores credential refs and timeouts, so correctness depends on careful CPU-local handling; mixed legacy/extended mediation paths complicate reasoning; `aa_profile_capget()`’s bit-packing loop is worth close review because it reconstructs caps from 32-bit chunks.

Study notes: compare the DFA path in `profile_capable()` to the older `rules->caps.*` path; `CAP_OPT_NOAUDIT` only suppresses/annotates auditing, not permission evaluation.
