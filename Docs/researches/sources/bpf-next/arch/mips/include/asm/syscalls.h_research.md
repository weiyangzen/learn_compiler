# Research: sources/bpf-next/arch/mips/include/asm/syscalls.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/syscalls.h`
- Prototype surface for MIPS-specific syscall entry points and compat helpers.
- Highlights include signal-return trampolines, MIPS MT affinity syscalls, and 32-bit compat entry points for `fallocate`, `fadvise64_64`, `readahead`, and `sync_file_range`.
- Study note: this header is ABI-facing glue; symbol names must match assembly/syscall-table references exactly.
