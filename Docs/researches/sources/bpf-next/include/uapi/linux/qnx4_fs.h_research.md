# Research: sources/bpf-next/include/uapi/linux/qnx4_fs.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/qnx4_fs.h`
- Purpose/integration: on-disk QNX4 filesystem layout definitions shared with userspace tools.
- Key symbols/deps: depends on `linux/types.h`, `linux/qnxtypes.h`, `linux/magic.h`; defines block/entry sizing constants, file/status flags, and disk-layout structs `qnx4_inode_entry`, `qnx4_link_info`, `qnx4_xblk`, `qnx4_super_block`.
- Risks/study notes: fields are little-endian or QNX typedef wrappers, so parsers must not treat them as native host structs blindly; fixed-name-size and extent-count constants shape disk parsing.
