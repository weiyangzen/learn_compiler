# Research: sources/bpf-next/arch/x86/boot/startup/efi-mixed.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/efi-mixed.S`
Implements mixed-mode EFI support, including 32-bit entrypoints, switching from 32-bit firmware execution into 64-bit kernel stub mode, and a thunk (`__efi64_thunk`) for temporarily re-entering 32-bit EFI services from 64-bit code. It manipulates GDT/CR0/CR3/EFER directly and builds temporary page tables in `.bss`; the main risk is architectural complexity around mode switches and ABI translation between x86-64 SysV and i386 call conventions.
