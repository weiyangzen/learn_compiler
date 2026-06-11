# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/param.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/param.h`
Purpose: UAPI process parameter constants. Key items: sets `EXEC_PAGESIZE` to 16384 and then includes generic params. Integration: userspace ABI for execution-page assumptions. Risks/study: this constant is fixed even though kernel page size is configurable elsewhere, so it is worth checking whether Hexagon user ABI intentionally standardizes on 16KB.
