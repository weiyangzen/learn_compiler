# Research: sources/bpf-next/arch/x86/include/asm/page_64_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/page_64_types.h`
Defines 64-bit stack sizing, IST indices, page-offset bases for 4-level vs 5-level paging, task-size macros, and `KERNEL_IMAGE_SIZE` policy with/without `CONFIG_RANDOMIZE_BASE`. Depends on `pgtable_l5_enabled()` and KASLR headers. Integration role: shared constant layer for 64-bit memory map, syscall/user address limits, and exception stack sizing. Study note: `__PAGE_OFFSET` is runtime `page_offset_base`, not a compile-time literal, so code must tolerate KASLR/LA57 relocation.
