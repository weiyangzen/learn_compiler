# Research: sources/bpf-next/include/linux/cpuidle.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpuidle.h`
Generic cpuidle framework contract: `cpuidle_state`, `cpuidle_device`, `cpuidle_driver`, governor registration, device/driver lifecycle, state usage accounting, context-tracking helpers, and CPU_PM wrapper macros for low-level idle entry. It integrates scheduler idle, timer broadcast, RCU/context tracking, suspend-to-idle, and optionally coupled-idle architectures; risks are subtle IRQ/RCU invariants in `ct_cpuidle_*`, state ordering requirements, and heavy `CONFIG_CPU_IDLE` fallback stubbing.
