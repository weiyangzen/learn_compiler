# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc97b.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc97b.h`
Defines the `NVC97B` DMA pushbuffer opcode encoding rather than a stateful register block. Important symbols are opcode, method count/offset, jump offset, and subdevice-mask fields; it integrates into channel command stream assembly, and the main risk is malformed bit packing producing invalid methods or control-flow in the DMA stream.
