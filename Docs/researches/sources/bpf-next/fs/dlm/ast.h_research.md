# Research: sources/bpf-next/fs/dlm/ast.h

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/dlm/ast.h`
- Purpose: header for DLM callback/AST APIs.
- Important symbols/configuration: declarations for skip analysis, callback allocation helper, enqueueing, and callback workqueue lifecycle.
- Dependencies: DLM internal structs defined elsewhere.
- Integration role: public internal contract between lock-management code and callback subsystem.
- Risks: minimal; correctness depends on callers supplying valid `dlm_lkb`/`dlm_ls` state.
- Study notes: use as the narrow API summary for `ast.c`.
