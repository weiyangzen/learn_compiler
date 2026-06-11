# Research: sources/bpf-next/arch/parisc/include/uapi/asm/mman.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/mman.h`
Purpose: PA-RISC mmap/mprotect/madvise/mlock UAPI constants.

Important symbols/configuration:
- Defines `PROT_*`, `MAP_*`, `MS_*`, `MCL_*`, `MADV_*`, and pkey flags.
- Includes arch-specific `MAP_TYPE` mask and legacy compatibility values.

Dependencies/integration:
- Shared with user-space memory-management APIs.

Risks/study notes:
- Constant values are ABI; some flags are arch-specific encodings rather than generic defaults.
