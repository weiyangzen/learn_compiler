# Research: sources/bpf-next/arch/x86/include/asm/unaccepted_memory.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/unaccepted_memory.h`
Purpose: platform-specific memory acceptance helpers for confidential-guest environments.

Important symbols/configuration: `arch_accept_memory(start, end)` branches on `X86_FEATURE_TDX_GUEST` and `CC_ATTR_GUEST_SEV_SNP`, calling `tdx_accept_memory()` or `snp_accept_memory()`, else panicking. `efi_get_unaccepted_table()` returns the EFI unaccepted-memory table via `__va()` unless `efi.unaccepted` is invalid.

Dependencies/integration: depends on EFI, TDX, SEV-SNP, CPU feature detection, and confidential-computing platform attributes. This participates in early memory bring-up for guest memory that must be explicitly accepted.

Risks/study notes: the fallback is `panic()`, so unsupported platforms are fatal rather than silent no-ops. Address conversion of EFI table pointers uses direct virtual mapping assumptions visible only through `__va()` here.
