# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/stat.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/stat.h`
Purpose: UAPI `stat` and `stat64` layouts. Integration role: filesystem/stat syscall ABI. Risks/study notes: field widths/order are ABI-critical; `STAT_HAVE_NSEC` advertises nanosecond timestamps.
