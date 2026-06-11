# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-syscall.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-syscall.sh`
- Purpose: stress test for livepatching `getpid` while many userspace processes are actively calling it.
- Key symbols: helper binary `test_klp-call_getpid`; module parameter `klp_pids`; sysfs counter `test_klp_syscall/npids`.
- Dependencies: CPU count via `getconf`, helper binary, livepatch syscall module, shell polling via `loop_until`.
- Integration role: validates transition completeness under heavy syscall churn and provides a per-task convergence counter.
- Risks/study notes: process count is capped at 128 to limit load; success depends on sysfs `npids` reaching zero before cleanup.
