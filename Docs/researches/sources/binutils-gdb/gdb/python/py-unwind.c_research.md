# Research: sources/binutils-gdb/gdb/python/py-unwind.c

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/py-unwind.c`
- Purpose: implements GDB’s Python frame unwinder interface, exposing `gdb.PendingFrame` and `gdb.UnwindInfo` objects to Python and installing a `frame_unwind_python` shim into each architecture.
- Important symbols: `pending_frame_object` stores `frame_info_ptr *` plus `gdbarch`; `unwind_info_object` stores the originating pending frame, a `frame_id`, and saved registers; `pyuw_object_attribute_to_pointer` extracts `sp`/`pc`/`special` fields from Python frame-id-like objects; `frame_unwind_python::{sniff,this_id,prev_register,dealloc_cache}` implement the native unwinder contract.
- Configuration/behavior: `pyuw_debug` is exposed through `set/show debug py-unwind`; `PENDING_FRAMEPY_REQUIRE_VALID` guards stale frame access; `pending_framepy_create_unwind_info` supports three frame-id construction modes depending on presence of `sp`, `pc`, and `special`.
- Dependencies: relies on GDB frame/value/register APIs (`frame-unwind.h`, `regcache.h`, `stack.h`, `user-regs.h`, `value_object_to_value`, `value_to_value_object`), Python runtime helpers from `python-internal.h`, and the observer/registry infrastructure for per-architecture unwinder registration.
- Integration role: `pyuw_on_new_gdbarch` prepends one Python unwinder shim per `gdbarch`; `sniff()` creates a temporary `PendingFrame`, calls `gdb._execute_unwinders`, validates the returned `(UnwindInfo, name)` tuple, and materializes a native cached register array used later by `prev_register()`.
- Risks: `pending_frame_object` manually heap-allocates `frame_info_ptr` because it is not trivially default-constructible; stale-frame handling is explicit and many methods error once `frame_info` becomes `nullptr`; `add_saved_register` silently drops optimized-out/unavailable values, which improves robustness but can hide Python-side mistakes; the cached frame uses manual placement construction plus manual destruction, so layout/count bugs would be serious.
- Study notes: this file is the clearest example of GDB’s Python boundary pattern: enter Python with `gdbpy_enter`, wrap native exceptions with `gdbpy_handle_gdb_exception`, and convert Python-returned objects into native cached state before leaving the interpreter.
