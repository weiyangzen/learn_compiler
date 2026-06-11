# Research: sources/bpf-next/kernel/rcu/Kconfig

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/Kconfig`
Purpose: build-time selection and tuning of RCU implementations and optional features.

Important symbols/configuration: core implementation choices `TREE_RCU`, `PREEMPT_RCU`, `TINY_RCU`, `TINY_SRCU`, `TREE_SRCU`; expert gate `RCU_EXPERT`; task-flavor options `TASKS_RCU`, `TASKS_RUDE_RCU`, `TASKS_TRACE_RCU`; topology/perf knobs `RCU_FANOUT`, `RCU_FANOUT_LEAF`; boosting/offload options `RCU_BOOST`, `RCU_NOCB_CPU`, `RCU_LAZY`, and related defaults.

Dependencies: many options derive from `SMP`, `PREEMPT*`, `HAVE_NMI`, `ARCH_HAS_NMI_SAFE_THIS_CPU_OPS`, `NO_HZ_FULL`, `PREEMPT_RT`, and `DEBUG`-adjacent config symbols.

Integration role: determines which source files under `kernel/rcu/` build and what runtime capabilities exist, including callback offload, lazy invocation, priority boosting, and task-based grace-period flavors.

Risks: several options are explicitly for testing/expert use and can significantly change performance, latency, or semantics. Defaults encode policy, for example `PREEMPT_RCU` on preemptible kernels and `TINY_RCU` only on non-SMP/non-preemptible systems.

Study notes: this file is important context for reading `Makefile`, `rcu.h`, and `rcuscale.c` because many code paths are compile-time eliminated. The help text documents intended workloads and tradeoffs more than strict implementation details.
