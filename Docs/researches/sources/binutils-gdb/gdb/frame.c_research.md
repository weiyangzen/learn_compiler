# Research: sources/binutils-gdb/gdb/frame.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame.c`
- Purpose: central frame-cache, frame-chain, unwinding, selected-frame, frame-ID, and frame-access implementation.
- Key symbols: `frame_info`, sentinel frame management, `frame_stash`, `get_current_frame`, `reinit_frame_cache`, `get_prev_frame{,_always}`, `compute_frame_id`, `frame_find_by_id`, register unwind/read/write helpers, `select_frame`, `get_frame_*`, `frame_follow_static_link`, stop-reason reporting, and maintenance `frame-id`.
- Dependencies: nearly every debugging subsystem: target memory/registers, unwinders, frame-base, symbols, language mode, threads, traceframes, dummy/inline/tailcall/sentinel frames, UI/CLI, obstack allocation, observers.
- Integration role: this is the backbone of GDB stack inspection. It lazily builds the frame chain, caches identities and unwind results, mediates selected/current frame semantics, and exposes higher-level queries like PC/function/SAL/base/register access.
- Risks: correctness depends on subtle cache invalidation, frame-ID stability, unwinder ordering, and cycle detection; many safeguards are heuristic (`inside_main_func`, zero-PC stop, saved-PC location check, `frame_id_inner` sanity checks) and can reject exotic but valid stacks.
- Study notes: `frame_info_ptr` is a reinflating smart wrapper designed specifically for frame-cache invalidation; `frame_stash` avoids O(n^2) frame lookups; inline and tailcall frames get special handling throughout to avoid false cycle detection and wrong caller semantics.
