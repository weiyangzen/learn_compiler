# Research: sources/bpf-next/lib/fdt_sw.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fdt_sw.c`
- Purpose: wrapper for the sequential-write `libfdt` unit.
- Important symbols/config: no local symbols beyond the include pair.
- Dependencies/integration: exists so the kernel can compile the shared `libfdt` implementation with kernel macros/types.
- Risks/study notes: wrapper-only file; implementation details are elsewhere.
