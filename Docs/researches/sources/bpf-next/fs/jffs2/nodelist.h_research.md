# Research: sources/bpf-next/fs/jffs2/nodelist.h

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/nodelist.h`
- Purpose: central JFFS2 internal header for endianness conversions, raw node/ref/frag/inocache structures, constants, inline helpers, and subsystem prototypes.
- Important symbols/config: endianness macros `cpu_to_je*`/`je*_to_cpu`, raw-node-ref flags (`REF_UNCHECKED`, `REF_OBSOLETE`, `REF_PRISTINE`, `REF_NORMAL`), inode states (`INO_STATE_*`), allocation modes (`ALLOC_*`), block dirtiness macros, core structs (`jffs2_raw_node_ref`, `jffs2_inode_cache`, `jffs2_full_dnode`, `jffs2_full_dirent`, `jffs2_node_frag`, `jffs2_eraseblock`), and wide prototype surface.
- Dependencies: Linux JFFS2 ABI header, private superblock/inode headers, xattr/ACL/summary headers, OS abstraction header (`os-linux.h` or `os-ecos.h`), and `debug.h`.
- Integration role: the shared ABI for nearly all JFFS2 implementation files in this subset.
- Risks: many invariants are encoded in bit-stealing and pointer-terminal conventions, especially `next_in_ino` ending at an inode-cache/xattr object; misuse of ref flags or inode states would cascade widely.
- Study notes: this header is the best entry point for understanding the filesystem’s object model before reading mount, GC, or write code.
