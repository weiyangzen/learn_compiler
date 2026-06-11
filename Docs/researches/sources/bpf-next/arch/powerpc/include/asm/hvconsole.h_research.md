# Research: sources/bpf-next/arch/powerpc/include/asm/hvconsole.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hvconsole.h`
- Purpose: HVC-over-hypervisor console declarations for pSeries VIO consoles.
- Important symbols: transfer limits `MAX_VIO_PUT_CHARS` and `SIZE_VIO_GET_CHARS`, `hvc_get_chars()`, `hvc_put_chars()`, `hvc_vio_init_early()`.
- Dependencies/integration: integrates with the generic hvc console layer and VIO firmware semantics.
- Risks/study notes: firmware only handles up to 16 bytes per call, so higher layers must chunk I/O.
