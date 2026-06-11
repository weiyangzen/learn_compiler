# Research: sources/bpf-next/arch/parisc/include/uapi/asm/stat.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/stat.h`
Purpose: PA-RISC `stat`/`stat64` user ABI.

Important symbols/configuration:
- `struct stat` uses 32-bit dev/inode/size-era layout with many reserved/spare fields.
- `struct stat64` provides larger fields but still preserves legacy shaping.
- `STAT_HAVE_NSEC` advertises nanosecond timestamps.

Dependencies/integration:
- Used by stat-family syscalls and libc ABI translation.

Risks/study notes:
- Comment explicitly notes 32-bit userspace expectations drive layout.
- Field order and widths are compatibility-critical.
