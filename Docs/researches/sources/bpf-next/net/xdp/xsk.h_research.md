# Research: sources/bpf-next/net/xdp/xsk.h

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xsk.h`
- Purpose: local AF_XDP shared definitions.
- Important symbols/config: version-1 mmap offset structs for ABI compatibility; `struct xsk_map_node` tracks socket membership in XSKMAPs; helpers/prototypes for socket casting and queue/pool registration.
- Dependencies/integration: used across `xsk.c`, `xskmap.c`, and queue/pool code.
- Risks/study notes: the explicit v1 structs signal ongoing ABI extension without breaking older userspace.
