# Research: sources/bpf-next/security/safesetid/lsm.c

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/safesetid/lsm.c`
- Purpose: SafeSetID enforcement logic for UID/GID transitions and non-transition uses of `CAP_SETUID`/`CAP_SETGID`.
- Important symbols: global RCU policy pointers `safesetid_setuid_rules` / `safesetid_setgid_rules`; lookup helpers `_setid_policy_lookup()` and `setid_policy_lookup()`; hooks `safesetid_task_fix_setuid()`, `safesetid_task_fix_setgid()`, `safesetid_task_fix_setgroups()`, `safesetid_security_capable()`.
- Dependencies/integration: registers via `DEFINE_LSM(...)` with hook set `{ task_fix_setuid, task_fix_setgid, task_fix_setgroups, capable }`; exports LSM ID `LSM_ID_SAFESETID`; policy content is supplied from `securityfs.c`.
- Risks/study notes: blocked transitions kill the task with `SIGKILL` before returning `-EACCES`, so policy mistakes are fatal to callers. The capability hook allows `CAP_OPT_INSETID` flows through and rejects other uses once a policy constrains the caller. `setid_policy_lookup()` redundantly writes `pol->type` under RCU read-side access; it matches construction-time state but is worth noticing when reviewing concurrency.
