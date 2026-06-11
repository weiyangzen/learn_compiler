# Research: sources/bpf-next/tools/testing/selftests/sched_ext/numa.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/numa.bpf.c`
Purpose: validates NUMA-aware SCX helpers by keeping tasks inside node-specific DSQs and selecting idle CPUs only within the task’s node. Important symbols: compat helpers `__COMPAT_scx_bpf_*_node`, `is_cpu_idle()`, `numa_select_cpu/enqueue/dispatch/init`, and rodata `__COMPAT_SCX_PICK_IDLE_IN_NODE`. Dependencies/integration: requires per-node idle support flag from userspace and creates one DSQ per node ID. Risks/study notes: this is a compatibility-sensitive test; it leans on `scx/compat` shims rather than hardwiring only newest helper names.
