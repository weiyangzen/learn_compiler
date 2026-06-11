# Research: sources/bpf-next/include/linux/alloc_tag.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/alloc_tag.h`
- Purpose: memory-allocation profiling/tagging infrastructure that records per-callsite byte and call counters using embedded codetags and per-CPU accounting.
- Important symbols/configuration: `struct alloc_tag`, kernel/module section descriptors, `DEFINE_ALLOC_TAG()` variants that place tags in the `"alloc_tags"` ELF section, static key `mem_alloc_profiling_key`, accounting helpers `alloc_tag_add()`, `alloc_tag_sub()`, `alloc_tag_read()`, inaccuracy markers, and wrapper macros `alloc_hooks_tag()` / `alloc_hooks()` for scoped tag propagation.
- Dependencies/integration: gated by `CONFIG_MEM_ALLOC_PROFILING`; builds on codetag framework, per-CPU storage, static keys, `current->alloc_tag`, and optional debug checks under `CONFIG_MEM_ALLOC_PROFILING_DEBUG`.
- Risks: behavior differs for built-in code, modules, and arches needing weak percpu symbols; incorrect tag ref lifecycle will skew both `bytes` and `calls`; debug mode treats a special sentinel `CODETAG_EMPTY` distinctly from `NULL`.
- Study notes: this header combines data layout, instrumentation macros, and fast-path accounting. The section-placement macros are crucial for discovering tags at runtime.
