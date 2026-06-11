# Research: sources/bpf-next/arch/alpha/include/uapi/asm/stat.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/stat.h`
- Purpose: provides Alpha `struct stat` and `struct stat64` layouts, including the legacy compact form and a wider form with nanosecond timestamps.
- Dependencies/integration/risk/study notes: layout is ABI, not implementation detail; the old `stat` uses 32-bit-ish device/inode fields while `stat64` expands them. Risk comes from mixed-width fields and silent incompatibility if libc/kernel disagree on which struct a syscall uses.
