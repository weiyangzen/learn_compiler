# Research: sources/bpf-next/arch/powerpc/include/asm/ultravisor.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ultravisor.h`
Purpose: wraps ultravisor operations in inline helpers and guards PTCR writes when Ultravisor firmware is present. Dependencies/integration: depends on `ucall_norets()`, firmware feature detection, and early device-tree scanning; risk/study note: `set_ptcr_when_no_uv()` encodes a critical privilege distinction, and the rest of the helpers are thin ABI-preserving call veneers.
