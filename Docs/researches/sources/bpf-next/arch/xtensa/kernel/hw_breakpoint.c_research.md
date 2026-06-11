# Research: sources/bpf-next/arch/xtensa/kernel/hw_breakpoint.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/hw_breakpoint.c`
Purpose: perf-backed hardware breakpoint/watchpoint management. Key symbols: slot alloc/free, `xtensa_wsr`, install/uninstall hooks, ptrace breakpoint cleanup, `restore_dbreak`, `check_hw_breakpoint`. Dependencies: debug register constants, perf events, per-CPU slot tracking. Integration role: bridges Xtensa IBREAK/DBREAK hardware into generic hw-breakpoint/perf/ptrace frameworks. Risks/study notes: limited to small `XCHAL_NUM_*BREAK`; kernel DBREAK hits are disabled and restored later rather than handled immediately.
