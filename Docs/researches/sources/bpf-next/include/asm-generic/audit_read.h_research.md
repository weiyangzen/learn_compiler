# Research: sources/bpf-next/include/asm-generic/audit_read.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/audit_read.h`
- Purpose: syscall-number fragment for audit classification of metadata/read-like operations.
- Important symbols: readlink, quotactl, and xattr/listxattr syscall numbers, including `*at` variants where available.
- Dependencies/integration: inclusion-based data file.
- Risks/study notes: mixed semantics like `quotactl` appearing here reflect audit policy choices rather than strict POSIX read/write taxonomy.
