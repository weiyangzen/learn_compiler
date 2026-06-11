# Research: sources/bpf-next/mm/early_ioremap.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/early_ioremap.c`
Purpose: common implementation of temporary early-boot mappings for architectures that need MMIO or physical memory access before full `ioremap()`/vmalloc infrastructure is available.

Important symbols/configuration:
- MMU path tracks fixed mapping slots with `prev_map[]`, `prev_size[]`, `slot_virt[]`.
- Core worker is `__early_ioremap()`, with wrappers `early_ioremap()`, `early_memremap()`, `early_memremap_ro()`, `early_memremap_prot()`.
- `early_ioremap_reset()` flips `after_paging_init`, after which arch hooks `__late_set_fixmap/__late_clear_fixmap` must exist if late use is allowed.
- `early_param("early_ioremap_debug", ...)` enables stack-dumping debug diagnostics.

Dependencies/integration:
- Built around fixmap slots (`FIX_BTMAP_BEGIN`, `NR_FIX_BTMAPS`, `__fix_to_virt`, `__early_set_fixmap`).
- Integrates with boot lifecycle via `late_initcall(check_early_ioremap_leak)`.
- Non-MMU configuration reduces to direct physical-address casts.

Risks:
- Slot exhaustion or mismatched unmap size/address is only detected with warnings; callers must be disciplined.
- Address/size alignment and wraparound checks are explicit because mistakes here would corrupt fixmap state very early in boot.
- Leak detection is post-facto only; lingering `prev_map[]` entries imply boot-time mapping misuse.

Study notes:
- `copy_from_early_mem()` shows the intended chunking pattern across limited fixmap window size.
- The distinction between `IO` and `NORMAL/RO/prot` mappings is entirely pgprot-driven over the same slot allocator.
