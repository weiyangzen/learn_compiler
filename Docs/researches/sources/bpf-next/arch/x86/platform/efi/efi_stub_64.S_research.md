# Research: sources/bpf-next/arch/x86/platform/efi/efi_stub_64.S

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/efi_stub_64.S`
- Purpose: x86_64 ABI adapter from Linux calling convention to native 64-bit EFI calling convention.
- Important symbols: `__efi_call`.
- Dependencies/config: uses `CALL_NOSPEC`, stack realignment, and register reshuffling.
- Integration role: common low-level helper for 64-bit EFI runtime invocations.
- Risks/study notes: short but critical; it is annotated `ANNOTATE_NOCFI_SYM` because EFI code has no CFI metadata, so control-flow tooling must be told not to object.
