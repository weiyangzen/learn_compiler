# Research: sources/bpf-next/include/linux/lsm_hook_defs.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm_hook_defs.h`
- Purpose: master list of LSM hooks expressed through `LSM_HOOK(...)` macro invocations.
- Important symbols: every hook signature, default return, and name across binder, ptrace, VFS, creds, networking, BPF, perf, io_uring, lockdown, etc.
- Dependencies/integration: included multiple times with different `LSM_HOOK` definitions to generate hook-head tables, static-call tables, callback unions, and dispatch code.
- Risks/study notes: this file is effectively an interface schema; hook ordering and defaults matter because generated framework code depends on them uniformly.
