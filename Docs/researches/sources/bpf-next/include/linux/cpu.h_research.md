# Research: sources/bpf-next/include/linux/cpu.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpu.h`
Top-level CPU device and lifecycle header: `struct cpu`, boot/init hooks, sysfs registration helpers, hotplug/device APIs, idle entry hooks, mitigation query APIs, and the `cpu_subsys` bus contract. It ties together device core, hotplug, SMT, PM-sleep, and speculation reporting; study the many `CONFIG_*` fallbacks because callers must tolerate no-op or stub behavior depending on SMP/hotplug/mitigation configuration.
