# Research: sources/binutils-gdb/gdb/python/py-record.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record.c`
- Purpose: defines the generic Python recording object model and dispatches per-method behavior to either btrace or full-recording backends.
- Important symbols: type objects `recpy_record_type`, `recpy_insn_type`, `recpy_func_type`, `recpy_gap_type`, `recpy_aux_type`; constructors `recpy_insn_new`, `recpy_func_new`, `recpy_gap_new`, `recpy_aux_new`; dispatchers `recpy_method`, `recpy_format`, `recpy_goto`, history/begin/end accessors; API entry points `gdbpy_start_recording`, `gdbpy_current_recording`, `gdbpy_stop_recording`.
- Dependencies: `py-record-btrace.h`, `py-record-full.h`, instruction base type from `py-instruction.h`, target/record runtime, current inferior thread lookup.
- Integration role: creates the public Python types and keeps method-specific logic out of Python callers; btrace provides most real functionality, full currently only reports identity.
- Risks: many methods return `NotImplementedError` for non-btrace modes, so callers need method awareness; objects store raw `thread_info*` and no explicit invalidation layer; `goto` docstring mentions `function_call` but implementation only accepts `RecordInstruction` in the btrace backend.
- Study notes: `RecordInstruction` inherits from the base instruction Python type via `tp_base = py_insn_get_insn_type()`; equality/hash for instruction/function/auxiliary objects is based on `(type, thread, method, number)`.
