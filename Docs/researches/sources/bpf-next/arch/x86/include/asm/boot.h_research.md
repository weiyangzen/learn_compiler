# Research: sources/bpf-next/arch/x86/include/asm/boot.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/boot.h`
- Purpose: defines boot/decompressor memory layout constants and boot-time APIs.
- Important symbols: `MIN_KERNEL_ALIGN[_LG2]`, `BOOT_HEAP_SIZE` by compression config, `BOOT_STACK_SIZE`, `BOOT_INIT_PGT_SIZE`, `BOOT_PGT_SIZE[_WARN]`, trampoline size/offset constants, `decompress_kernel()`, `trampoline_32bit_src()`.
- Dependencies/integration: depends on paging constants and boot protocol headers; used by compressed kernel and trampoline setup.
- Risks/study notes: the build-time `CONFIG_PHYSICAL_ALIGN` check is strict; 64-bit page-table sizing comments encode boot decompressor assumptions, especially around 5-level paging and KASLR.
