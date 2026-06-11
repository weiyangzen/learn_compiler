# Research: sources/bpf-next/fs/nfsd/auth.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/auth.c`
- Purpose: Maps incoming RPC credentials plus export policy into the effective Linux credentials used by an NFSD worker thread.
- Important symbols/configuration: `nfsexp_flags` picks export flags by pseudoflavor; `nfsd_setuser` constructs override creds, applies `ALLSQUASH`/`ROOTSQUASH`, substitutes anonymous uid/gid when needed, updates group lists, and adjusts effective capabilities with `cap_drop_nfsd_set` / `cap_raise_nfsd_set`.
- Dependencies/integration: Relies on `svc_cred`, `svc_export`, kernel cred APIs, export flavor tables, and current-thread credential override semantics.
- Risks/study notes: This function mutates task creds by first reverting any prior override, then installing a new one. Group handling differs sharply by squash mode, so export flavor configuration materially affects permission behavior.
