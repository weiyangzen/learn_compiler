# Research: sources/elfutils/libdwfl/dwfl_frame.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/dwfl_frame.c`
Core process/thread/frame attachment and unwinding driver. Important symbols are `dwfl_attach_state()`, `dwfl_getthreads()`, `dwfl_getthread_frames()`, `dwfl_thread_getframes()`, `state_fetch_pc()`, `state_alloc()`, and `__libdwfl_process_free()`; dependencies include EBL ABI metadata, backend register counts, unwind internals, and callback contracts for thread enumeration/register seeding/detach. Integration role is stack walking for live processes or cores; risks/study points are cached attach errors, architecture/backend discovery heuristics, callback-driven lifetime rules, and the frame-state machine (`PC_SET`, `PC_ERROR`, `PC_UNDEFINED`).
