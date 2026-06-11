# Research: sources/bpf-next/arch/parisc/boot/Makefile

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/boot/Makefile`
Small boot-image Makefile that turns `vmlinux` or `compressed/vmlinux` into `image`/`bzImage` via `objcopy`, and delegates compressed-image creation to the `compressed` subdir. Its integration role is to bridge the top-level arch build to the bootloader payload format; study the `CONFIG_KERNEL_UNCOMPRESSED` switch because it changes whether the boot image wraps raw `vmlinux` or the self-extracting binary.
