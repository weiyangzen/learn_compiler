# Research: sources/bpf-next/arch/x86/include/uapi/asm/bootparam.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/bootparam.h`
Purpose: core x86 boot protocol UAPI, defining `setup_header`, `boot_params`, boot flags, EFI/EDID fields, zeropage layout, and subarch IDs. Important symbols: `struct setup_header`, `struct boot_params`, `E820_MAX_ENTRIES_ZEROPAGE`, `enum x86_hardware_subarch`, `XLF_*`, `LOADED_HIGH`, `KASLR_FLAG`. Dependencies/integration: shared between bootloaders, decompressor, kernel entry, Xen PV boot, and firmware handoff logic. Risks/study notes: this is a hard external ABI with packed offsets called out in comments; any field interpretation must respect exact layout and protocol versioning.
