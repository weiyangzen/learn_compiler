# Research: sources/bpf-next/arch/parisc/kernel/patch.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/patch.c`
- Purpose: runtime text patching for read-only kernel or module text, including safe remapping through fixmap when strict RWX protections prevent direct writes.
- Important symbols/configuration: `patch_map()`, `patch_unmap()`, `__patch_text_multiple()`, `__patch_text()`, `patch_text()`, `patch_text_multiple()`, `patch_text_stop_machine()`. `patch_lock` serializes fixmap use. Mapping choice depends on `CONFIG_STRICT_MODULE_RWX` and `CONFIG_STRICT_KERNEL_RWX`.
- Dependencies: cache/TLB helpers from `<asm/cacheflush.h>`, fixmap APIs, `core_kernel_text()`, `vmalloc_to_page()`, `virt_to_page()`, and `stop_machine_cpuslocked()`.
- Integration role: arch backend for live instruction replacement, likely consumed by jump-label, kprobes, alternatives, or tracing code. It explicitly flushes D-cache, I-cache, and TLBs around writes.
- Risks: only writes in 4-byte chunks and assumes instruction alignment; crossing a page boundary triggers remap logic that must flush the temporary alias correctly; correctness depends on stop-machine use for global patching and on cache/TLB maintenance ordering.
- Study notes: the key idea is “write through a temporary writable alias, then flush aliases.” `__patch_text_multiple()` is the core path; the public wrappers mainly add stop-machine synchronization.
