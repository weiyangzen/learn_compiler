# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/tm.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/tm.h`
Purpose: publishes transactional memory abort cause codes used by kernel and KVM. Dependencies/integration: user-visible numeric reason codes; risk/study note: comment says bit 0 maps to TEXASR persistent-failure state, which is the key semantic.
