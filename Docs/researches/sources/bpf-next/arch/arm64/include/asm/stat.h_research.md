# Research: sources/bpf-next/arch/arm64/include/asm/stat.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stat.h`
Purpose: compat-only arm64 `stat64` ABI layout. It defines the struct fields, padding, and `STAT64_HAS_BROKEN_ST_INO`. Integration: used by 32-bit compat syscalls; risk is exact userspace ABI compatibility.
