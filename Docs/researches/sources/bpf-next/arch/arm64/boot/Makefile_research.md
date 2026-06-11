# Research: sources/bpf-next/arch/arm64/boot/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/Makefile`
Purpose: build `Image` from `vmlinux`, compress it into multiple formats, build `image.fit`, and wire in EFI zboot packaging. Important configuration is `OBJCOPYFLAGS_Image`, `EFI_ZBOOT_*` variables, and inclusion of `drivers/firmware/efi/libstub/Makefile.zboot`; risks are mostly artifact-format correctness and dependency on `dtbs-list`/`_kernel_codesize` symbol extraction.
