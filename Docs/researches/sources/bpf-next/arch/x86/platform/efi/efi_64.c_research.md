# Research: sources/bpf-next/arch/x86/platform/efi/efi_64.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi_64.c`
- Purpose: x86_64 EFI runtime implementation: dedicated EFI page tables, VA-space allocator for runtime regions, mixed-mode thunk plumbing, permission tightening, and runtime call context switching.
- Important symbols: `efi_alloc_page_tables()`, `efi_sync_low_kernel_mappings()`, `efi_setup_page_tables()`, `efi_map_region()`, `efi_update_mem_attr()`, `arch_efi_call_virt_setup()` / `_teardown()`, mixed-mode `efi_thunk_*` variable helpers, and `efi_set_virtual_address_map()`.
- Dependencies/config: x86_64 page-table APIs, temporary mm switching, SEV/CC handling, LASS toggling, EFI mixed mode, runtime memattr table support, and assembly thunk helpers.
- Integration role: makes EFI runtime viable and relatively safe on 64-bit, including 32-bit firmware on 64-bit kernels and runtime variable service wrappers.
- Risks/study notes: this file is dense because it combines address-space construction, security policy, and firmware ABI adaptation. Mixed-mode support is especially delicate: arguments must be physically reachable and runtime locking is explicit.
