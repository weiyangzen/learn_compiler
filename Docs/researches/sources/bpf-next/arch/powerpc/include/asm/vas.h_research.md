# Research: sources/bpf-next/arch/powerpc/include/asm/vas.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/vas.h`
Purpose: common in-kernel API and data structures for Virtual Accelerator Switch windows on PowerNV and pSeries, including user-window lifetime tracking and send/receive window attributes. Dependencies/integration: ties together mm context accounting, process references, NX/GZIP coprocessor exposure, hypervisor capability queries, and user-space ioctl API from `vas-api.h`; risk/study note: window lifecycle spans pid/mm references, DLPAR/migration closure, and CP_ABORT side effects, so ownership/refcount rules are the main study point.
