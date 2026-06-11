# Research: sources/bpftrace/src/ksyms.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/ksyms.h`
- Purpose: declares the `Ksyms` resolver façade.
- Important symbols: single public API `resolve(addr, show_offset, perf_mode, show_debug_info)`.
- Dependencies: `config.h`, optional `<blazesym.h>`.
- Integration role: hides backend-specific caches/handles and compile-time feature selection from callers.
- Risks: copy is deleted but move is not declared; lifetime is effectively non-movable due to owning raw backend handles.
- Study notes: BCC cache handle is stored as `void *`, matching BCC C API opacity.
