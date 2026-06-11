# Research: sources/bpf-next/include/linux/crash_core.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crash_core.h`
Crash dump core/kdump header exposing crash memory range representation, crash-kexec hooks, ELF header preparation, hotplug notifications for kdump images, and optional dm-crypt key support. It integrates kexec, architecture crash handlers, and memory topology updates; callers must branch on `CONFIG_CRASH_DUMP`, and study should focus on reserved-memory protection hooks and hotplug-event semantics.
