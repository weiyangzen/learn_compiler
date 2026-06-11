# Research: sources/bpf-next/arch/loongarch/include/asm/efi.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/efi.h`
Architecture EFI hooks and address policy. It declares init/runtime helpers, framebuffer setup, virtual-call no-op wrappers, alignment constants, and preferred image/load offsets such as `EFI_RT_VIRTUAL_OFFSET` and `EFI_KIMG_PREFERRED_ADDRESS`. Integration is EFI boot/runtime setup; study the relationship to DMW windows and 2 MiB kernel alignment.
