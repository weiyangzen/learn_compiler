# Research: sources/bpf-next/security/landlock/cred.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/cred.c`
Purpose: registers Landlock credential hooks and manages ruleset lifetime across cred copy/free and exec. Important symbols: `hook_cred_transfer()`, `hook_cred_prepare()`, `hook_cred_free()`, and audit-only `hook_bprm_creds_for_exec()` resetting `domain_exec`. Dependencies: kernel LSM hook infrastructure, `cred.h`, `ruleset.h`, `setup.h`. Integration role: ensures Landlock domains are refcounted correctly across cred cloning and deferred release, and tracks exec boundaries for audit suppression rules. Risks/study notes: `hook_cred_transfer()` does a struct copy after incrementing the old domain ref; any future mutable cred fields need corresponding copy/lifetime review.
