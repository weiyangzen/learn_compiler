# Research: sources/bpf-next/fs/afs/afs_vl.h

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/afs_vl.h`
Purpose: Volume Location protocol constants and record layouts. Important symbols: `AFS_VL_PORT`, `VL_SERVICE`, `YFS_VL_SERVICE`, `enum AFSVL_Operations`, `enum AFSVL_Errors`, `struct afs_vldbentry`, `struct afs_uvldbentry__xdr`.
Integration role: ABI definitions for VLDB queries and YFS endpoint/cell-name extensions.
Study notes: server records can be indexed by address, index, or UUID; YFS adds endpoint-oriented operations and wider server counts.
