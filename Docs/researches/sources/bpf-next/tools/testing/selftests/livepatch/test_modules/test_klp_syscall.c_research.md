# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_syscall.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/test_klp_syscall.c`
- Purpose: livepatch module replacing `sys_getpid` and tracking which supplied PIDs have reached the patched implementation.
- Key symbols: arch-specific `FN_PREFIX`; module param array `klp_pids`; counters `npids`, `npids_pending`; sysfs attribute `npids`; replacement `lp_sys_getpid()`.
- Dependencies: livepatch API, `mutex`, sysfs/kobject API, `current->pid`, `task_tgid_vnr(current)`.
- Integration role: kernel side of the syscall-transition stress test.
- Risks/study notes: hardcodes `klp_pids[NR_CPUS]`, so userspace caps process count accordingly. The sysfs `npids` counter is the observable convergence metric.
