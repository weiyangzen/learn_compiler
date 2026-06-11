# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_bcast.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_bcast.c`
Purpose: Mali-450 broadcast unit support, mainly for PP control fanout. Key symbols: `lima_bcast_enable()` builds a PP mask from active processors; `lima_bcast_hw_init()` seeds broadcast/interrupt masks; resume/reset/mask-irq reuse that init. Dependencies: `lima_device`/pipe/IP arrays and `lima_regs.h`. Integration role: used by the PP pipe to drive multiple PP cores together on Mali-450. Risks/study notes: suspend/fini are empty; masking preserves upper 16 bits from the current register, so understanding broadcast register layout matters.
