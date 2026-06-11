# Research: sources/bpf-next/include/uapi/linux/qnxtypes.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/qnxtypes.h`
- Purpose/integration: foundational QNX4 on-disk scalar/extent typedefs used by `qnx4_fs.h`.
- Key symbols/deps: depends on `linux/types.h`; defines `qnx4_nxtnt_t`, `qnx4_ftype_t`, `qnx4_xtnt_t`, and qnx4-specific mode/uid/gid/off/nlink typedefs.
- Risks/study notes: all types are explicit little-endian or byte-sized aliases, reinforcing that QNX4 parsing must handle endianness manually.
