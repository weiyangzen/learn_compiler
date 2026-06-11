# Research: sources/bpf-next/drivers/firmware/efi/libstub/x86-5lvl.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/x86-5lvl.c`
- Purpose: x86_64 helper for toggling 5-level paging in EFI stub context.
- Important symbols/config: `efi_no5lvl`, `efi_setup_5level_paging()`, `efi_5level_switch()`, trampoline buffer `la57_toggle`.
- Dependencies: CPUID/CR4/GDT helpers, low 32-bit-addressable allocation, trampoline symbols from assembly, memory-protection adjustment.
- Integration role: lets x86 stub honor `no5lvl` or enable LA57 before entering the decompressed kernel.
- Risks/study notes: switching must happen in 32-bit mode with paging off, which is why the trampoline and temporary page tables must be below 4 GiB.
