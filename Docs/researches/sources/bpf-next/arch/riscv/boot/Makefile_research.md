# Research: sources/bpf-next/arch/riscv/boot/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/Makefile`
Purpose: boot artifact builder for raw `Image`, compressed variants, simple loader binary, XIP image, and EFI zboot integration.

Important symbols/configuration: `OBJCOPYFLAGS_Image`, `loader.bin`, `xipImage`; targets `Image`, `Image.*`, `loader`, `loader.bin`; `EFI_ZBOOT_PAYLOAD`, `EFI_ZBOOT_BFD_TARGET`, `EFI_ZBOOT_MACH_TYPE`; includes `Makefile.zboot`.

Dependencies/integration: turns `vmlinux` into bootable artifacts; `loader.S` embeds `Image`; `loader.lds` controls placement.

Risks: binary-generation steps strip notes/comments and rely on objcopy/linker behavior; `loader` is minimalist and assumes payload-only packaging.

Study notes: useful when tracing how `make Image*` differs from `vmlinux`.
