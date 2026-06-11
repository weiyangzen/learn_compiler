# Research: sources/binutils-gdb/gdb/frame.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame.h`
- Purpose: public API and core terminology for frame objects, frame IDs, frame navigation, register/memory access, printing, and backtrace settings.
- Key symbols: naming conventions, `scoped_restore_selected_frame`, `frame_type`, `frame_info_ptr`, frame construction/query APIs, unwind stop reasons, register/memory helpers, frame printing settings, `set_backtrace_options`.
- Dependencies: CLI options, frame-id, intrusive list support, language and symbol-related forward declarations.
- Integration role: canonical header for most stack-related operations inside GDB; other subsystems consume this rather than touching `frame.c` internals.
- Risks: API surface is large and mixes modern and deprecated entry points; comments explicitly warn about historical hacks around selected-frame globals and unsafe mutation helpers like `put_frame_register`.
- Study note: the header documentation is unusually valuable here because it spells out intended semantics for prefixes like `get_frame_*` vs `frame_unwind_*` vs `frame_unwind_caller_*`.
