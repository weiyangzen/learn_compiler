# Research: sources/bpf-next/arch/parisc/boot/compressed/vmlinux.lds.S

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/boot/compressed/vmlinux.lds.S`
Linker script for the compressed bootloader: fixes the load base, emits the decompressor head first, places the compressed payload, then forces boot code/data/BSS above the eventual extracted kernel area using `SZ_end`, `SZparisc_kernel_start`, and `KERNEL_BINARY_TEXT_START`. It is ABI/binary critical; risks are overlap bugs, 64-bit section quirks, and the explicit discard list for dynamic/unwind sections.
