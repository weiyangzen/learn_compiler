# Research: sources/bpf-next/include/linux/cpuhotplug.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpuhotplug.h`
Declares the CPU hotplug state machine, including the ordered `enum cpuhp_state` space and the setup/add/remove APIs for single- and multi-instance callbacks. It is the central integration point for per-subsystem CPU bringup/teardown ordering; main risks are ordering mistakes, calling variants that imply immediate startup/teardown side effects, and confusion between control-CPU, target-CPU, and online-thread phases.
