# Research: sources/bpf-next/fs/quota/quota_tree.h

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quota_tree.h`
- **Purpose:** Minimal shared on-disk layout definitions for quota-tree blocks.
- **Important symbols/config:** `struct qt_disk_dqdbheader` stores free-list linkage and entry count for a data block. `QT_TREEOFF` fixes the tree root block number to `1`.
- **Dependencies:** Included by `quota_tree.c` and `quota_v2.c`; assumes little-endian on-disk encoding via `__le*`.
- **Integration role:** Defines the block header ABI for v2 quota tree data blocks.
- **Risks:** Layout stability matters; any field changes are on-disk format changes.
- **Study notes:** The header is intentionally padded to 16 bytes so data-entry packing in a quota block is predictable.
