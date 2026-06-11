# Research: sources/bpf-next/arch/x86/boot/compressed/mem.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/mem.c`
- Purpose: early support for accepting unaccepted memory on confidential-computing guests.
- Important symbols/configuration: `early_is_tdx_guest()`, `arch_accept_memory()`, `init_unaccepted_memory()`.
- Dependencies/integration: uses TDX/SEV headers and helpers, EFI config-table lookup via `efi.c`, and `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID` from `efi.h`; `misc.c` calls `init_unaccepted_memory()` and `accept_memory()`.
- Integration role: lets the decompressor prepare memory that firmware/hypervisor marked as unaccepted before decompressing into it.
- Risks: unknown platform when unaccepted memory exists is fatal; early TDX detection uses raw CPUID signature matching before later broader guest init.
- Study notes: `init_unaccepted_memory()` reinitializes `unaccepted_table` even if EFI stub may have done so already, covering relocation/copy cases.
