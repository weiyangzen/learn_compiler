# Research: sources/bpf-next/arch/arm/include/asm/efi.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/efi.h`
Purpose: ARM EFI interface and stub/kernel glue. Important symbols are `efi_init`, `arm_efi_init`, mapping APIs, `arch_efi_call_virt_*` setup/teardown, TTBR0 PAN-aware `arch_efi_call_virt` override, `efi_set_pgd`, `MAX_UNCOMP_KERNEL_SIZE`, `EFI_PHYS_ALIGN`, initrd address limit helper, and `efi_capsule_flush_cache_range`. Depends on cache/MMU/uaccess/highmem/fixmap machinery and EFI core types; it integrates runtime services, virtual mapping, and stub constraints. Risks/study: runtime service calls may temporarily alter user-access state, and cache/MMU assumptions are tightly coupled to EFI entry/exit sequencing.
