# Research: sources/bpf-next/mm/usercopy.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/usercopy.c`
- Purpose: hardened usercopy guardrail for `copy_to_user()` / `copy_from_user()` paths. It validates a kernel pointer range before exposure or overwrite and aborts on suspicious objects.
- Important symbols: `check_stack_object()` classifies stack ranges (`NOT_STACK`, `GOOD_FRAME`, `GOOD_STACK`, `BAD_STACK`); `check_heap_object()` validates kmap/vmalloc/slab/compound-page objects; `check_kernel_text_object()` rejects kernel text aliases; `__check_object_size()` is the exported front door; `usercopy_abort()` emits `pr_emerg` then `BUG()`.
- Configuration and policy: gated by `CONFIG_HARDENED_USERCOPY*`, `CONFIG_ARCH_HAS_CURRENT_STACK_POINTER`, `CONFIG_STACK_GROWSUP`, and the `validate_usercopy_range` static key. Boot param `hardened_usercopy=` toggles `enable_checks`, applied in `late_initcall(set_hardened_usercopy)`.
- Dependencies/integration: uses stack helpers (`task_stack_page`, `arch_within_stack_frames`, `current_stack_pointer`), allocator internals (`page_slab`, `__check_heap_object` from `"slab.h"`), vmalloc metadata (`find_vmap_area`), and linker symbols (`_stext`, `_etext`, `lm_alias`). `__check_object_size` and `validate_usercopy_range` are exported for wider MM/uaccess integration.
- Risks and study notes: non-compound page allocations are intentionally not fully range-checked across page boundaries; vmalloc validation is skipped when `pagefault_disabled()`; overflow handling relies on the early zero-length exit plus `check_bogus_address()`. Good reading order is `__check_object_size()` then the per-region helpers.
