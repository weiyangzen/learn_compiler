# Research: sources/bpf-next/arch/x86/platform/efi/Makefile

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/Makefile`
- Purpose: build manifest for x86 EFI platform support.
- Important symbols/config: common objects plus `efi_$(BITS).o`, `efi_stub_$(BITS).o`, optional mixed-mode thunk object, and optional `runtime-map.o`; disables KASAN and GCOV here.
- Dependencies: `CONFIG_EFI`, `CONFIG_EFI_MIXED`, `CONFIG_EFI_RUNTIME_MAP`.
- Integration role: assembles the per-arch EFI runtime, stub, memmap, and quirk code needed by x86.
- Risks/study notes: `KASAN_SANITIZE := n` is significant because EFI low-level code runs in fragile contexts and is intentionally kept out of sanitizer instrumentation.
