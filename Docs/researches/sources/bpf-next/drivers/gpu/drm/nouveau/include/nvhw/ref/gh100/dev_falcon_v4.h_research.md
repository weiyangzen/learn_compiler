# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_falcon_v4.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_falcon_v4.h`
Reference definitions for GH100 Falcon mailbox registers and a hardware-config bit indicating RISC-V boot ROM privilege lockdown. This is low-level firmware/microcontroller plumbing used by Falcon/FSP management code; study note is the split between writable mailboxes and read-only HWCFG2 capability state, with risk from assuming mailbox protocol semantics not present here.
