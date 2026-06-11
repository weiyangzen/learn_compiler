# Research: sources/bpf-next/fs/hfsplus/bnode.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/bnode.c`
- Purpose: page-backed HFS+ B-tree node I/O, caching, validation, lifetime management, and unlink/free behavior.
- Important symbols: `hfs_bnode_read()/write()/clear()/copy()/move()` are the byte-granular primitives; `hfs_bnode_read_key()` understands variable keys and the attributes tree special case; `hfs_bnode_find()` loads/validates descriptors and record-offset tables; `hfs_bnode_put()` frees deleted nodes and optionally zeroes them if the volume attribute requires it.
- Dependencies/integration: core dependency of all HFS+ B-tree code. It ties node ids to pages via `node_size_shift`, uses a hash cache under `hash_lock`, and consults `hfs_bnode_need_zeroout()` based on HFS+ volume-header flags.
- Risks/study notes: many helpers sanitize invalid offsets/lengths through `is_bnode_offset_valid()` and `check_and_correct_requested_length()`, showing explicit hardening against malformed on-disk trees. Node creation and lookup serialize through a `HFS_BNODE_NEW` waitqueue protocol to avoid duplicate loads.
