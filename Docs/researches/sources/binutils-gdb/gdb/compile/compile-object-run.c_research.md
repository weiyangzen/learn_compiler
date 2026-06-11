# Research: sources/binutils-gdb/gdb/compile/compile-object-run.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-object-run.c`
- Purpose: invokes the injected `_gdb_expr` function in the inferior and performs deferred cleanup/printing when the dummy frame is unwound.
- Important symbols: `do_module_cleanup` owns the moved `compile_module`, prints `compile print` results from the out buffer, unlinks objfile/source/object files, clears symtab users, and frees itself; `compile_object_run` builds function arguments and calls `call_function_by_hand_dummy`.
- Run-time marshaling: copies the wrapper function type away from the objfile via `copy_type_recursive`, passes the register-block pointer as arg0 and optional out buffer as arg1, and uses `value_from_pointer` to construct call arguments.
- Error handling: catch path checks whether the dummy-frame destructor is already registered/executed and manually invokes cleanup if needed.
- Integration role: terminal execution phase after `compile_object_load`.
- Risks/study notes: cleanup is intentionally deferred to dummy-frame destruction, so file/object lifetimes span the inferior call; correctness depends on generated wrapper ABI matching loader expectations.
