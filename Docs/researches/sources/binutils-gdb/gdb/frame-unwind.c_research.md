# Research: sources/binutils-gdb/gdb/frame-unwind.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame-unwind.c`
- Purpose: implements frame unwinder registration, selection, helper constructors for unwound register values, and maintenance CLI for enabling/disabling unwinders.
- Key symbols: `standard_unwinders`, per-`gdbarch` unwinder table, `frame_unwind_{prepend,append}_unwinder`, `frame_unwind_find_by_frame`, helper constructors like `frame_unwind_got_memory`, and maintenance commands under `maint frame-unwinder`.
- Dependencies: frame core, target-provided unwinders, dummy/inline/tailcall unwinders, gdbarch, CLI option processing, frame cache reinit.
- Integration role: this is the unwinder dispatcher. It decides which unwinder claims a frame and provides tooling to inspect or override that decision during debugging or tests.
- Risks: sniffer exceptions are partially swallowed only for `NOT_AVAILABLE_ERROR`; disabled unwinders can turn missing-unwinder situations into user-visible errors; ordering is critical, especially tailcall before inline.
- Study note: prepend inserts after the fixed standard unwinders, not at vector index 0, preserving mandatory priority of dummy/tailcall/inline handlers.
