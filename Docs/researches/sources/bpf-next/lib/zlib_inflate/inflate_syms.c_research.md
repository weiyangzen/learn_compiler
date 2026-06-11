# Research: sources/bpf-next/lib/zlib_inflate/inflate_syms.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inflate_syms.c`
- Export surface for kernel inflate consumers.
- Exports workspace sizing, lifecycle/API entry points, the blob helper, and the incomplete-input helper; the file’s role is ABI exposure, not algorithmic logic.
