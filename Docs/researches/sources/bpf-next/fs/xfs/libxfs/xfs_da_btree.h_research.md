# Research: sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.h

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_da_btree.h`
- Purpose: public interface and core in-memory types for DA Btree operations shared by directory and attribute code.
- Important symbols: `struct xfs_da_geometry`, `struct xfs_da_args`, `struct xfs_da_state{,_path,_blk}`, `struct xfs_da3_icnode_hdr`, `enum xfs_dacmp`, op flags such as `XFS_DA_OP_{JUSTCHECK,ADDNAME,OKNOENT,CILOOKUP,LOGGED}`.
- Dependencies: includes `xfs_da_format.h` concepts implicitly via types like `xfs_dablk_t`, `xfs_da_node_entry`; consumed by dir/attr/node code and buffer verification code.
- Integration role: defines the contract for all higher-level directory/attr operations to pass geometry, transaction, fork selection, hash/name inputs, and lookup results through a single argument object.
- Risks: `xfs_da_args` is mutable scratch state as well as input, so fields like `blkno`, `index`, `value`, `cmpresult`, and remote-attr tracking can be overwritten across calls. `xfs_da_state` path depth is capped by `XFS_DA_NODE_MAXDEPTH`; callers rely on that fixed bound being sufficient.
- Study notes: `xfs_da_geometry` explains almost all address math used elsewhere; `xfs_da_args` explains how lookup/add/remove/replace share one call shape; `XFS_DA_LOGRANGE` is the standard logging helper used throughout metadata update code.
