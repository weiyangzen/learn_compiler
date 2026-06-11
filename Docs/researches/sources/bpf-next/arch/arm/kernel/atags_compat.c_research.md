# Research: sources/bpf-next/arch/arm/kernel/atags_compat.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/atags_compat.c`
Purpose: converts deprecated `param_struct` boot parameters into standard ATAG lists. Important symbols/config: legacy `struct param_struct`, helper `memtag()`, `build_tag_list()`, and public `convert_to_tag_list()`. Dependencies/integration: uses UAPI `asm/setup.h` tag definitions and runs only when old bootloader parameter blocks are detected. Risks/study: compatibility-only path with machine-specific conditionals; uses integer-pointer arithmetic and in-place `memmove`, so layout assumptions are delicate.
