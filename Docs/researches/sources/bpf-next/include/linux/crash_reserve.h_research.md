# Research: sources/bpf-next/include/linux/crash_reserve.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crash_reserve.h`
Crashkernel reservation interface: parsed command-line outputs, crash resources, CMA handling, architecture defaults, and generic reservation entry points. It integrates early boot memory reservation with arch policy; study the `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION` split and the default low-memory/alignment constants, since those define reserved-memory ABI and placement behavior.
