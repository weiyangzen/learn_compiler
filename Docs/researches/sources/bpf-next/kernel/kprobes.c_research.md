# Research: sources/bpf-next/kernel/kprobes.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kprobes.c`
Purpose: full kprobes/kretprobes core: registration, aggregation of multiple probes at one address, optimized-jump probes, ftrace-backed probes, blacklist enforcement, module/init-text teardown, debugfs/sysctl exposure, and kretprobe instance management.

Important symbols/configuration:
- Global structures: `kprobe_table[]`, `kprobe_blacklist`, `kprobe_mutex`, per-CPU `kprobe_instance`.
- Probe lookup/lifecycle: `get_kprobe()`, `register_kprobe()`, `unregister_kprobe[s]()`, `enable_kprobe()`, `disable_kprobe()`, `kill_kprobe()`.
- Aggregation: `aggr_pre_handler()`, `aggr_post_handler()`, `init_aggr_kprobe()`, `register_aggr_kprobe()`.
- Optimization under `CONFIG_OPTPROBES`: instruction slot caches, optimizer thread/lists, `optimize_kprobe()`, `unoptimize_kprobe()`, `wait_for_kprobe_optimizer()`.
- Ftrace mode under `CONFIG_KPROBES_ON_FTRACE`: `arm_kprobe_ftrace()`, `disarm_kprobe_ftrace()`.
- Address safety/blacklisting: `_kprobe_addr()`, `check_kprobe_address_safe()`, `within_kprobe_blacklist()`.
- Kretprobes: `register_kretprobe[s]()`, `pre_handler_kretprobe()`, trampoline/rethook handlers, instance pool management.
- Init/debug integration: `init_kprobes()`, optional `init_optprobes()`, debugfs files `list`, `enabled`, `blacklist`.

Dependencies:
- Deeply tied to arch hooks (`arch_prepare_kprobe`, `arch_arm_kprobe`, relocation/optprobe helpers, blacklist helpers).
- Uses kallsyms, ftrace, modules, jump labels, static calls, perf ksymbol events, CPU hotplug, RCU/RCU Tasks, rethook or objpool depending on config.

Integration role:
- Central instrumentation substrate for dynamic breakpoint and return probes, shared by many tracing/debugging features.

Risks:
- Extremely concurrency-heavy: mixes mutexes, RCU, text patching, CPU hotplug exclusion, optimizer worker state.
- Behavior changes substantially by config (`OPTPROBES`, `KPROBES_ON_FTRACE`, `KRETPROBE_ON_RETHOOK`, modules, debugfs, sysctl).
- Address canonicalization and safety filtering are critical to avoid probing reserved/noinstr/init-freed text.
- Optimizer queues and delayed unoptimization/freeing are subtle; use-after-free avoidance depends on ordering and grace periods.

Study notes:
- Start with non-optimized register/unregister flow, then layer in aggregation, then optprobes.
- The “aggregator” concept is key: one hash-table entry can represent multiple logical probes at the same address.
