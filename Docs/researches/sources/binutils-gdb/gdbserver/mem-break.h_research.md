# Research: sources/binutils-gdb/gdbserver/mem-break.h

Source group: `group-000409-30d614488096`
Grouped report: `Docs/researches/groups/group-000409-30d614488096_research.md`

## `sources/binutils-gdb/gdbserver/mem-break.h`
- Purpose: Public interface for breakpoint, watchpoint, fast tracepoint, and breakpoint-shadowing services used by the rest of `gdbserver`.
- Important symbols/configuration: Z-packet constants `'0'`..`'4'`; `enum raw_bkpt_type`; opaque `breakpoint`, `gdb_breakpoint`, `fast_tracepoint_jump`, `raw_breakpoint`; APIs for insert/delete/query, condition/command management, fast tracepoint jump control, clone/free/validate operations.
- Dependencies: `gdbsupport/break-common.h` for shared breakpoint/watchpoint enums and types.
- Integration role: defines the contract that OS/arch target backends and generic server logic use for software/hardware breakpoint support.
- Risks: callers must respect lifecycle distinctions between “delete”, “free without uninserting”, and “mark inserted out”; some APIs return protocol-style tri-state results (`0`, `-1`, `1 unsupported`).
- Study notes: pair this header with `mem-break.cc`; the header is the best map of available services and intended ownership boundaries.
