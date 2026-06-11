# Research: sources/bpf-next/mm/execmem.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/execmem.c`
Purpose: executable-memory allocator for modules/text-patching/JIT-like users, with architecture-provided address ranges and optional ROX cache for reusing executable mappings safely.

Important symbols/configuration:
- Global `execmem_info` describes per-`execmem_type` ranges (`start/end`, alignment, pgprot, flags, fallback ranges).
- `execmem_alloc()`, `execmem_alloc_rw()`, `execmem_free()`, `execmem_is_rox()` are the public core API.
- `CONFIG_ARCH_HAS_EXECMEM_ROX` enables `execmem_cache`, a maple-tree-backed allocator for ROX blocks with delayed free and direct-map invalidation handling.
- `execmem_arch_setup()` is weak and lets architectures supply policy; otherwise default range is `[VMALLOC_START, VMALLOC_END]` with `PAGE_KERNEL_EXEC`.

Dependencies/integration:
- Uses vmalloc/vmap APIs, maple trees, memory permission APIs (`set_memory_nx/rw/rox`), module/KASAN helpers, text-patching support, and workqueues.
- The ROX cache integrates with `find_vm_area()`, `VM_ALLOW_HUGE_VMAP`, and direct-map permission control via `set_direct_map_valid_noflush()`.

Risks:
- Permission transitions are subtle: RW conversion, trapping-insn refill, ROX restore, and delayed frees must stay ordered.
- ROX cache free path can defer reclamation when maple-tree allocations fail; correctness depends on pending-free bookkeeping.
- `execmem_validate()` only checks minimal fields; bad arch-supplied ranges can still cause runtime allocation failures.

Study notes:
- `execmem_cache_populate_alloc()` is the key path: allocate executable area, poison with trap instructions, set ROX, insert into free tree, then suballocate.
- `EXECMEM_MODULE_DATA` is intentionally mapped `PAGE_KERNEL` in `execmem_init_missing()`, unlike executable types.
