# Research: sources/bpf-next/include/crypto/padlock.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/padlock.h`
VIA PadLock driver constants: alignment, log prefix, algorithm priorities, and stack alignment selection by `CONFIG_64BIT`. Integration role is shared configuration for the driver’s assembly/C glue. Risks are low but hardware-facing: alignment and priority values directly shape registration/stack assumptions.
