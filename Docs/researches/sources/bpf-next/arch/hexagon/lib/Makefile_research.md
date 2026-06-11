# Research: sources/bpf-next/arch/hexagon/lib/Makefile

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/lib/Makefile`
Purpose: selects Hexagon-specific lib routines. Key items: checksum, memcpy/memset, aligned memcpy helper, and software divide/mod objects. Integration: these back exported symbols and compiler runtime needs. Risks/study: absence of memmove reinforces that only selected libc-like primitives are replaced.
