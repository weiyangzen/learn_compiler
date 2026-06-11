# Research: sources/bpf-next/include/linux/pipe_fs_i.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pipe_fs_i.h`
Internal pipe implementation header for VFS/fs code. It defines pipe buffer flags, `pipe_buffer`, ring index representation (`pipe_index_t`, `union pipe_index`), `pipe_inode_info`, buffer operation hooks (`pipe_buf_operations`), many inline occupancy/fullness helpers, and pipe allocation/accounting/resize APIs. Dependencies are deep kernel MM/VFS types (`page`, `file`, `user_struct`, watch queues); main risks are concurrency and ring invariants, especially the power-of-two `ring_size`, head/tail arithmetic via truncated `pipe_index_t`, and buffer lifecycle ordering (`confirm` before `try_steal`, `release` after nulling `buf->ops`).
