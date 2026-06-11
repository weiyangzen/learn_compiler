# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fsp_pri.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fsp_pri.h`
Defines GH100 FSP private register ranges for message-queue heads/tails and queue head/tail addresses, each indexed over eight queues. This integrates with firmware communication infrastructure; study the difference between message counters and queue addresses, and watch for off-by-one/index misuse across the parallel arrayed registers.
