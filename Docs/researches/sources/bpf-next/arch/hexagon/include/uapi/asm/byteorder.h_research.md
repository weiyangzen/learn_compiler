# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/byteorder.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/byteorder.h`
Purpose: userspace/kernel byte-order definition. Key items: exposes `__BYTEORDER_HAS_U64__` for GCC/non-strict or kernel builds and includes little-endian byteorder. Integration: shared endian ABI. Risks/study: architecture is fixed little-endian here.
