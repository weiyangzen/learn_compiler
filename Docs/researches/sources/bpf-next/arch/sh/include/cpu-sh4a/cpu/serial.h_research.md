# Research: sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/serial.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4a/cpu/serial.h`
Single extern declaration for `sh7722_sci_port_ops`, with a comment pinning it to `serial-sh7722.c`. This is a narrow linkage header between generic SCI code and SH7722-specific port ops; risk is low, but it is easy to miss because the only contract is symbol naming.
