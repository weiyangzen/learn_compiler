# Research: sources/bpf-next/include/linux/cpu_pm.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpu_pm.h`
Declares the CPU power-management notifier model for per-CPU and per-cluster low-power transitions via `enum cpu_pm_event` and enter/exit helpers. It integrates platform idle/suspend/hotplug code with context-saving drivers; the critical invariant is that notifications are issued with interrupts disabled, and `CONFIG_CPU_PM` off collapses everything to benign stubs.
