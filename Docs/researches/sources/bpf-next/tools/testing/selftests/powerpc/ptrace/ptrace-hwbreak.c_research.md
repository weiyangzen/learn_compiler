# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-hwbreak.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-hwbreak.c`
Purpose: ptrace-side hardware breakpoint test covering legacy `PTRACE_SET_DEBUGREG`, `PPC_PTRACE_SETHWDEBUG` exact/range modes, kernel-access-to-userspace cases, DAWR-sized ranges, and multi-watchpoint setups. Important symbols/config: `glvar`, `big_var`, `gstruct`, helper workload `test_workload()`, `check_success()`, breakpoint builders, and numerous specific test functions. Integration role: counterpart to perf watchpoint testing, focused on ptrace semantics and stop addresses. Risks/study notes: many helpers `exit(-1)` on error, tests depend on stop `si_addr` falling within aligned ranges, and 8xx gets special handling because trap semantics differ.
