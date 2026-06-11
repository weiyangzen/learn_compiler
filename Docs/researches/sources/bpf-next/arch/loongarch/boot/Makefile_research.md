# Research: sources/bpf-next/arch/loongarch/boot/Makefile

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/boot/Makefile`
Purpose: build stripped ELF/EFI boot artifacts and zboot payloads. Key items: strips comment/note/build-id sections, emits `vmlinux.elf` and binary `vmlinux.efi`, sets zboot payload/machine/BFD targets by word size, and includes the generic EFI zboot makefile. Integration: final boot artifact packaging. Risks/study: image transformation is architecture-specific but relies heavily on generic EFI stub infrastructure.
