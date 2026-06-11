# Research: sources/bpf-next/arch/arm64/include/asm/pkeys.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pkeys.h`
Purpose: arm64 protection-key allocation and VMA extraction helpers. Key pieces are `ARCH_VM_PKEY_FLAGS`, `arch_max_pkey() == 8`, `vma_pkey()`, allocation-map macros over `mm->context.pkey_allocation_map`, and `mm_pkey_alloc()`/`mm_pkey_free()`. Integration: ties VMA flags and POE-backed runtime permission checks together; risk is that execute-only uses EPAN/PAN3 instead of a real pkey (`execute_only_pkey()` returns `-1`), so callers must not assume x86-like semantics.
