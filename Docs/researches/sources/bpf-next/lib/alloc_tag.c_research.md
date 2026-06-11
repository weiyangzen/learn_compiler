# Research: sources/bpf-next/lib/alloc_tag.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/alloc_tag.c`
- Purpose: core of kernel memory-allocation profiling. It registers allocation codetags, exposes `/proc/allocinfo`, manages per-tag counters, and handles compressed/uncompressed page-tag reference schemes.
- Important symbols: `mem_alloc_profiling_key` and `mem_profiling_compressed` are static keys controlling runtime overhead; `alloc_tag_cttype` is the registered codetag type; `page_alloc_tagging_ops` hooks page extension initialization; `alloc_tag_init()` wires up procfs, module-tag VM space, and codetag registration.
- Module integration: under `CONFIG_MODULES`, the file maintains a separate executable-vmap-backed tag area for module sections via a maple tree (`mod_area_mt`), with reservation, alignment, cleanup, and replacement paths (`reserve_module_tags()`, `release_module_tags()`, `replace_module()`).
- Early boot/sysctl behavior: `early_param("sysctl.vm.mem_profiling", ...)` parses early boot enable/disable and optional `compressed` mode; a sysctl handler later exposes runtime toggling, except when profiling has been shut down or debug mode blocks writes.
- Dependencies: heavy interaction with codetag infrastructure, page extensions, procfs/seq_file, modules, maple tree, KASAN shadow allocation, static keys, and per-CPU allocation helpers. This is a deep MM/tooling integration point.
- Risks/study notes: many shutdown paths permanently disable profiling if addressability, alignment, or backing-memory assumptions fail. Compressed mode relies on `NR_UNUSED_PAGEFLAG_BITS`, so scaling with many kernel/module tags is constrained. The debug-only early-PFN tracking intentionally accepts a small race to avoid complexity.
