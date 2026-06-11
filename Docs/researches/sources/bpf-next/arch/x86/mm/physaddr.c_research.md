# Research: sources/bpf-next/arch/x86/mm/physaddr.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/physaddr.c`
Purpose: arch-specific virtual-to-physical validation and, under debug config, conversion helpers for x86 32-bit and 64-bit kernels.

Important symbols/configuration:
- 64-bit:
  - `__phys_addr()` under `CONFIG_DEBUG_VIRTUAL`
  - `__virt_addr_valid()`
  - distinguishes high kernel mapping (`__START_KERNEL_map`) from direct map.
- 32-bit:
  - `__phys_addr()` under `CONFIG_DEBUG_VIRTUAL`
  - `__virt_addr_valid()`
  - rejects vmalloc and fixmap regions.
- Exports both `__phys_addr` and `__virt_addr_valid`.

Dependencies:
- globals/macros like `phys_base`, `KERNEL_IMAGE_SIZE`, `PAGE_OFFSET`, `FIXADDR_START`, `max_low_pfn`, `is_vmalloc_addr()`, `slow_virt_to_phys()`.

Integration role:
- Safety/validation layer underneath `__pa()`/`virt_addr_valid()` style checks, especially in debug builds.

Risks:
- 64-bit arithmetic uses carry-style comparisons (`x > y`) to distinguish mapping regions; easy to misread.
- 32-bit debug path calls `slow_virt_to_phys()` for cross-checking, so it is correctness-oriented rather than cheap.

Study notes:
- Read alongside `physaddr.h`; header validates physical width, this file validates virtual-region provenance.
