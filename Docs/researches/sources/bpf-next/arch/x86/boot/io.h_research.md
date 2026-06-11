# Research: sources/bpf-next/arch/x86/boot/io.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/io.h`
Introduces the `port_io_ops` indirection layer for `inb/outb/outw`, defaulting to native port I/O but allowing TDX to override them with hypercall-backed implementations. This header is an important integration seam because it lets common early boot code stay oblivious to whether port I/O is real hardware I/O or mediated by the confidential-computing environment.
