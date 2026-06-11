# Research: sources/bpf-next/arch/arm64/include/asm/efi.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/efi.h`
Purpose: arm64 EFI runtime/calling conventions, mappings, and stub-side placement rules. Key symbols: `efi_init()`, `arch_efi_call_virt`, runtime stack tracking via `efi_rt_stack_top`, `efi_get_max_initrd_addr()`, `efi_get_kimg_min_align()`, `efi_set_pgd()`, `efi_virtmap_load/unload()`. Depends on MMU, TLB, FPSIMD/NEON, cpufeatures, and boot alignment rules; integrates with EFI stub and runtime services execution. Risks/study: KASLR-disabled alignment handling is subtle, and EFI IRQ flag save/restore intentionally ignores Linux PMR-based masking.
