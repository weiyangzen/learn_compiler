# Research: sources/bpf-next/fs/hfsplus/hfsplus_raw.h

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/hfsplus_raw.h`
- Thin raw-format include wrapper for on-disk HFS+ definitions; this file itself defines no structs beyond include guards.
- Important role: centralizes inclusion of `linux/hfs_common.h`, which must provide raw HFS+/catalog/fork/unicode structure layouts referenced throughout the rest of the code.
- Dependencies/integration: included by both `hfsplus_fs.h` and implementation files such as `inode.c` and `unicode.c`; it is the boundary between in-memory driver state and on-disk wire layout.
- Risks/study notes: almost all ABI/on-disk assumptions are external to this snippet, so analysis of raw structure packing, endianness fields, and format constants depends on unavailable headers.
