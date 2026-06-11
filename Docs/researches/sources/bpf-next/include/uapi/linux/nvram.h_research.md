# Research: sources/bpf-next/include/uapi/linux/nvram.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/nvram.h`
Purpose: minimal `/dev/nvram` ioctl and offset helper ABI. It exposes `NVRAM_INIT`, `NVRAM_SETCKS`, `NVRAM_FIRST_BYTE`, and `NVRAM_OFFSET(x)`, depending only on `<linux/ioctl.h>`. Risks/study: the offset helper is semantic, not safety-checked, so callers must know they are passing logical NVRAM offsets rather than absolute addresses.
