# Research: sources/bpf-next/fs/afs/afs_fs.h

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/afs_fs.h`
Purpose: AFS fileserver RPC constants and server-side error numbers. Important symbols: `AFS_FS_PORT`, `FS_SERVICE`, `enum AFS_FS_Operations`, `enum AFS_FS_Errors`.
Integration role: protocol opcode/error reference for RPC construction and response handling.
Study notes: includes 64-bit fetch/store opcodes and capability probes; error codes include volume state conditions such as `VMOVED`, `VOVERQUOTA`, `VSALVAGE`.
