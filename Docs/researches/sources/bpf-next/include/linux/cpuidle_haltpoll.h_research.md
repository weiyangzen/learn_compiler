# Research: sources/bpf-next/include/linux/cpuidle_haltpoll.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpuidle_haltpoll.h`
Thin wrapper exposing arch-specific haltpoll enable/disable hooks only when `CONFIG_ARCH_CPUIDLE_HALTPOLL` is enabled. Integration is minimal and arch-driven; the main note is that generic code can call it unconditionally, but it may compile to empty stubs.
