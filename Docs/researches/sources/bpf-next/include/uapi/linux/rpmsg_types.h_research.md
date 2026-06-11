# Research: sources/bpf-next/include/uapi/linux/rpmsg_types.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rpmsg_types.h`
- Purpose: defines endian/bitwise-tagged scalar types used in RPMsg protocol structs elsewhere.
- Important symbols/config: `__rpmsg16`, `__rpmsg32`, `__rpmsg64`.
- Dependencies/integration: depends only on `linux/types.h`; intended for protocol-layout headers to distinguish wire values from host integers.
- Risks: semantic safety relies on sparse/bitwise annotations; plain C compilers do not enforce much.
- Study notes: this is a type-tagging convenience header, not a protocol definition by itself.
