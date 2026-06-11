# Research: sources/bpf-next/arch/loongarch/kernel/efi-header.S

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/efi-header.S`
- Purpose/keys: macro generating PE/COFF EFI stub header, optional header, and `.text`/`.data` section table for LoongArch32/64 EFI boot images.
- Deps/role: included into early boot image assembly to make the kernel EFI-loadable.
- Risks/notes: all offsets/sizes are linker-symbol dependent and firmware-visible; PE/COFF header mistakes cause bootloader rejection long before kernel code runs.
