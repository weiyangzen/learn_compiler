# Research: sources/bpf-next/arch/s390/boot/boot.h

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/boot.h`
- Purpose: central early-boot interface/header for the s390 boot loader, decompressor, and setup code.
- Important symbols: `struct vmlinux_info` describes key linked-image offsets/sizes; declares numerous early-boot services for physmem, IPL reporting, command-line parsing, facility checks, randomization, paging setup, and printing; defines `boot_*` log macros and address translation helpers like `__kernel_va()`/`__kernel_pa()`.
- Dependencies: low-level s390 types, physmem enums, stacktrace/printk support, and many boot-global symbols emitted by linker scripts or other boot objects.
- Integration/risk/study notes: this header is effectively the boot subsystem ABI; the address-conversion macros encode KASLR/identity/absolute-lowcore assumptions that recur throughout early boot.
