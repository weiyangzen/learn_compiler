# Research: sources/bpf-next/arch/x86/include/asm/efi.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/efi.h`
- Purpose: very broad x86 EFI interface covering runtime mapping policy, mixed-mode thunking, FPU handling, page-table setup, runtime calls, and EFI memmap plumbing.
- Important symbols: loader signatures, `EFI_UNACCEPTED_UNIT_SIZE`, argument-count macros `__efi_nargs*`, `efi_fpu_begin/end()`, 64-bit runtime call path `__efi_call` and `arch_efi_call_virt`, mixed-mode helpers `efi64_thunk`, `efi_is_mixed()`, `efi_runtime_supported()`, `efi_fn_call`/`efi_mixed_call`, numerous remap/page-table/memmap externs, runtime map copy helpers.
- Dependencies/integration: ties together EFI core, FPU state, IBT toggling, KASAN quirks, page tables, mixed 32/64-bit firmware ABI, boot params, and secure boot mode.
- Risks/study notes: the mixed-mode thunk argument-mapping macros are the most subtle part; they encode calling-convention translation for many EFI protocols and are ABI-critical. Runtime services VA stability and `efi_disable_ibt_for_runtime` are also important design points.
