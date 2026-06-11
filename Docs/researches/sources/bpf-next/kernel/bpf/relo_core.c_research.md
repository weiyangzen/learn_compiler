# Research: sources/bpf-next/kernel/bpf/relo_core.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/relo_core.c`
- Thin wrapper that vendors the userspace libbpf CO-RE relocation implementation into the kernel tree build.
- Integration role: directly includes `../../tools/lib/bpf/relo_core.c` rather than duplicating logic.
- Study note: behavior is defined by the imported libbpf source, not by code in this file.
