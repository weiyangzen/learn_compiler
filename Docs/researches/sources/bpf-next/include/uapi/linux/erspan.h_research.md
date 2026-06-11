# Research: sources/bpf-next/include/uapi/linux/erspan.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/erspan.h`
- Defines ERSPAN metadata-mode tunnel payloads: `erspan_md2` for version-2/type-III metadata and `erspan_metadata` as a versioned union that also supports the v1 index form.
- This is packet-format ABI, not a syscall API; study the endian-dependent bitfields (`__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD`) carefully because layout correctness depends on byteorder configuration.
