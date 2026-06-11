# Research: sources/bpf-next/arch/powerpc/kexec/ranges.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/ranges.c`
- Purpose: Central memory-range collection/manipulation library for PPC kexec/kdump.
- Important symbols/config:
  - Generic helpers under `CONFIG_KEXEC_FILE || CONFIG_CRASH_DUMP`: `realloc_mem_ranges()`, `add_mem_range()`, `sort_memory_ranges()`, `remove_mem_range()`.
  - Range sources:
    - Firmware/platform: RTAS, OPAL, `/reserved-ranges`, PCI TCE.
    - Current kernel artifacts: initrd, hash page table, kernel image.
    - Crash-specific: full memory map with exclusions and explicit backup region.
  - Public collectors:
    - `get_reserved_memory_ranges()`
    - `get_exclude_memory_ranges()`
    - `get_usable_memory_ranges()`
    - `get_crash_memory_ranges()`
- Dependencies/integration:
  - Feeds loaders in `elf_64.c`/`file_load_64.c` and crash metadata refresh in `crash.c`.
  - Uses OF properties, `for_each_mem_range()`, `crashk_res`, `crashk_cma_ranges`, and `crash_exclude_mem_range()`.
- Risks:
  - `add_mem_range()` only merges with the first overlapping range it finds; correctness depends on later `sort_memory_ranges(..., true)` in some call sites.
  - Multiple code paths depend on inclusive end-address semantics; off-by-one handling is easy to get wrong.
  - `remove_mem_range()` assumes the removed range is fully contained within one existing entry.
- Study notes:
  - This file defines the actual memory-policy model for PPC kexec/kdump; most higher-level code delegates to it.
  - Track which collectors sort/merge their results and which do not.
