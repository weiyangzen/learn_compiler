# Research: sources/bcc/examples/lua/memleak.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/memleak.lua`
- Purpose: Lua port of a malloc/kmalloc leak detector that tracks outstanding allocations and aggregates by stack trace.
- Key symbols/config: BPF text template with `sizes`, `allocs`, `stack_traces`; CLI options inject `SIZE_FILTER`, `STACK_FLAGS`, `SHOULD_PRINT`, and `SAMPLE_EVERY_N`; supports user-space `malloc/free` or kernel `__kmalloc/kfree`.
- Integration/risk/study notes: depends on Lua helper modules (`argparse`, `posix`, `table.values`) and symbol cache resolution; example notes a TODO around kernel `__kmalloc` return probe attachment, so kernel mode is less polished.
