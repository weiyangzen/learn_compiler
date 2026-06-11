# Research: sources/bpf-next/arch/x86/include/asm/page_32_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/page_32_types.h`
Defines 32-bit x86 virtual/physical layout constants: `__PAGE_OFFSET`, `TASK_SIZE`, `KERNEL_IMAGE_SIZE`, thread/IRQ stack sizing, and mask widths that differ under `CONFIG_X86_PAE`. It depends on `CONFIG_PAGE_OFFSET`, `CONFIG_X86_PAE`, and exports runtime globals like `__VMALLOC_RESERVE`. Integration role: baseline ABI for 32-bit paging, user/kernel split, linker/KASLR limits, and vmalloc sizing. Risk/study note: PAE advertises `__PHYSICAL_MASK_SHIFT=52` even though real PFN limit is smaller; comments explain this is deliberate for PROT_NONE/inverted entries.
