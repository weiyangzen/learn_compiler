# Research: sources/bpf-next/include/uapi/linux/jffs2.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/jffs2.h`
Purpose: on-flash JFFS2 node format and constants. Important symbols: magic values, compression IDs, compatibility/nodetype bits, xattr prefixes, packed integer wrapper types (`jint16_t/jint32_t/jmode_t`), raw node structs (`jffs2_raw_inode`, `dirent`, `xattr`, `xref`, `summary`), and union `jffs2_node_union`. Dependencies/integration: includes `<linux/magic.h>` and UAPI types; shared by flash tools, fsck/image builders, and kernel filesystem code parsing raw eraseblocks. Risks/study notes: everything here is storage ABI, not in-memory convenience layout; endian wrappers and CRC-covered regions must be interpreted exactly, and many structs are variable-length or packed.
