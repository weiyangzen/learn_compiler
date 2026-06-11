# Research: sources/bpf-next/tools/include/uapi/linux/fs.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/fs.h`
Purpose: large filesystem/block/procfs UAPI header covering common structs, flags, and ioctl numbers. Important content includes clone/dedupe/trim structs, `fsxattr`, inode flag constants, `RWF_*` per-I/O flags, numerous block and filesystem ioctls, and newer procfs query structs like `pm_scan_arg` and `procmap_query`; dependencies are `limits.h`, `ioctl.h`, `types.h`, conditional `fscrypt.h`, and conditional `mount.h`. Integration role: this is a central ABI aggregation point for generic FS control paths, block-device operations, and memory-map/procfs querying. Risks/study notes: the surface is very heterogeneous and version-sensitive; many fields have strict zeroing/size rules, several interfaces are historical or compatibility-oriented, and ioctl numbers/struct layouts are ABI, not implementation detail.
