# Research: sources/bpf-next/include/linux/gfp_types.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gfp_types.h`
Purpose: canonical definition and documentation of GFP flag bits and common composite GFP masks. Key symbols/configuration: `___GFP_*` bit positions, typed `__GFP_*` masks, grouped docs for mobility/watermark/reclaim/action modifiers, and common combinations like `GFP_KERNEL`, `GFP_ATOMIC`, `GFP_TRANSHUGE`. Dependencies/integration: consumed by `gfp.h`, MM tracing, and slab/page allocator code; bit numbering must stay synchronized with trace/perf tooling per comment. Risks/study notes: this file is effectively ABI for in-kernel alloc semantics, so bit changes are broad-impact; comments are part of the contract and worth reading closely.
