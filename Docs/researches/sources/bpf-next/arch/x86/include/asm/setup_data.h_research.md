# Research: sources/bpf-next/arch/x86/include/asm/setup_data.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/setup_data.h`
- Defines additional setup-data payloads: `pci_setup_rom` and `efi_setup_data`.
- Integration is boot/kexec external ABI for passing ROM and EFI metadata. Risk is ABI stability: these structs sit on top of `struct setup_data` and contain flexible/raw-address fields.
