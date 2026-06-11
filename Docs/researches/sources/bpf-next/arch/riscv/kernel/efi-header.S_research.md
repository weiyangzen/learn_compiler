# Research: sources/bpf-next/arch/riscv/kernel/efi-header.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/efi-header.S`
- Purpose: macro that emits the PE/COFF EFI application header in the kernel image.
- Important symbols/config: `__EFI_PE_HEADER`, section table entries for `.text` and `.data`, `IMAGE_FILE_MACHINE_RISCV{32,64}` selection.
- Dependencies: linker-defined size symbols, PE constants, `CONFIG_64BIT`, Clang-specific size symbol handling.
- Integration role: included from `head.S` when `CONFIG_EFI` is enabled to make the kernel directly bootable as an EFI application.
- Risks: layout is ABI-sensitive; comments and symbol arithmetic imply tight coupling to linker script variables and stub entry point placement.
- Study notes: code/data sizes differ slightly for Clang because of alternative symbol availability.
