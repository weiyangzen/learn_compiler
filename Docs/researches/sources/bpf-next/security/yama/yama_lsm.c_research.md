# Research: sources/bpf-next/security/yama/yama_lsm.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/yama/yama_lsm.c`
Implements Yama’s ptrace policy LSM. Key symbols are the scope constants and `ptrace_scope`, the `ptrace_relation` exception list managed with RCU/workqueue cleanup, `PR_SET_PTRACER` handling in `yama_task_prctl`, ancestry checks (`task_is_descendant`, `ptracer_exception_found`), enforcement hooks (`yama_ptrace_access_check`, `yama_ptrace_traceme`), sysctl registration, and `DEFINE_LSM(yama)`. Dependencies are LSM hooks, task/workqueue/sysctl APIs, capability checks, and task lifetime rules; integration role is narrow but security-critical ptrace mediation. Risks/study notes: relation invalidation is asynchronous, audit reporting is deferred via task_work because cmdline lookup can sleep, and sysctl writes are capability-gated with monotonic “max scope” locking.
