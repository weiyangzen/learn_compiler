# Research: sources/bpf-next/arch/s390/kernel/entry.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/entry.h`
- C-visible declarations for assembly entry points, trap/syscall helpers, restart/IRQ handlers, stack allocation, and amode31 section markers.
- Integration role is tying `entry.S` to C code such as exception handlers, syscall backends, and boot/setup code; the `__amode31_*` symbols are notable because other files sort or reference those sections explicitly.
