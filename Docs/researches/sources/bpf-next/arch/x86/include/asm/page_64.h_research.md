# Research: sources/bpf-next/arch/x86/include/asm/page_64.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/page_64.h`
Provides 64-bit page helpers around `page_64_types.h`: virtual-to-physical translation (`__phys_addr*`), page clearing (`clear_pages`, `clear_page`), `copy_page` declaration, and `task_size_max()` using `alternative_io()` for LA57-aware user-space limits. Depends on CPU feature patching (`alternative.h`, `cpufeatures.h`), KMSAN, and globals like `phys_base`. Integration role: hot-path low-level MM primitives selected by runtime CPU features. Risks: inline asm clobber assumptions are subtle; `__phys_addr_symbol()` enforces kernel-image bounds and can BUG on misuse.
