# Research: sources/bpf-next/security/lockdown/lockdown.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lockdown/lockdown.c`
Purpose: implements kernel lockdown state transitions, the `locked_down` LSM hook, command-line parsing, and securityfs control. Important symbols: `kernel_locked_down`, `lockdown_levels[]`, `lock_kernel_down()`, `lockdown_param()`, `lockdown_is_locked_down()`, LSM hook/init functions, and securityfs file ops `lockdown_read()`/`lockdown_write()`. Dependencies: security framework, `lockdown_reasons` strings from broader kernel security code, LSM macros, securityfs. Integration role: global coarse-grained restriction layer independent of Landlock/LoadPin. Risks/study notes: transitions are monotonic upward only; writes via securityfs cannot relax state once tightened.
