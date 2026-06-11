# Research: sources/bpf-next/arch/x86/platform/efi/efi_stub_32.S

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi_stub_32.S`
- Purpose: IA32 assembly stub for calling EFI `SetVirtualAddressMap()` in physical mode with paging temporarily disabled.
- Important symbols: `efi_call_svam`.
- Dependencies/config: uses `__PAGE_OFFSET`, `EFI_svam` offset, CR0 paging bit manipulation, and updates the `efi.runtime` pointer after the call.
- Integration role: low-level bridge used by `efi_32.c` during virtual-mode transition.
- Risks/study notes: this is extremely stateful code: it jumps to the flat alias of itself, rebases the stack by subtracting `PAGE_OFFSET`, disables paging, calls firmware, then restores paging and returns.
