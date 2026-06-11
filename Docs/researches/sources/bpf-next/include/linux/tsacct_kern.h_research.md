# Research: sources/bpf-next/include/linux/tsacct_kern.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tsacct_kern.h`
- Purpose: taskstats/accounting kernel hooks, with config-based stubs.
- Important symbols/configuration: `bacct_add_tsk()` under `CONFIG_TASKSTATS`; `xacct_add_tsk()`, `acct_update_integrals()`, `acct_account_cputime()`, `acct_clear_integrals()` under `CONFIG_TASK_XACCT`.
- Dependencies: `linux/taskstats.h`.
- Integration role: lets generic task lifecycle/accounting code call into taskstats features without scattering ifdefs.
- Risks: disabled configs turn calls into no-ops, so functionality disappears silently unless callers depend on return values elsewhere.
- Study notes: useful mainly as a build-time abstraction boundary.
