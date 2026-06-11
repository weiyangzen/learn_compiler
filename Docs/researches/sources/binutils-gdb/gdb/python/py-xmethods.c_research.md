# Research: sources/binutils-gdb/gdb/python/py-xmethods.c

Source group: `group-000344-00eb9e4a7ed3`
Grouped report: `Docs/researches/groups/group-000344-00eb9e4a7ed3_research.md`

## `sources/binutils-gdb/gdb/python/py-xmethods.c`
- Purpose: implements Python-backed xmethods (“debug methods”), including matcher discovery, worker construction, argument-type/result-type queries, and invocation.
- Important symbols: `python_xmethod_worker` wraps a Python worker object and the matched `this` type; `invoke_match_method` checks matcher `enabled`, then calls its `match` method; `gdbpy_get_matching_xmethod_workers` aggregates matchers from objfiles, current program space, and global `gdb.xmethods`.
- Configuration/behavior: cached Python string objects `py_match_method_name` and `py_get_arg_types_method_name` are initialized once; `do_get_result_type` is backward-compatible and treats missing `get_result_type` as acceptable, returning success with `nullptr` result type.
- Dependencies: depends on extension-language interfaces (`extension-priv.h`), objfile/program-space Python wrappers, `value_to_value_object`, `convert_value_from_python`, and GDB type/value casting helpers.
- Integration role: bridges native method resolution to Python extensibility. Matchers return either `None`, a single worker, or a sequence of workers; worker invocation casts `obj` to the expected `this` type form, packages arguments as `gdb.Value` objects, calls the Python worker, then converts the return back into a native `value`.
- Risks: discovery concatenates matcher sequences repeatedly, so failures anywhere abort the whole lookup; worker return values and `get_arg_types`/`get_result_type` outputs are only type-checked at runtime; `PyTuple_SetItem` steals references, so ownership correctness is critical.
- Study notes: the key design pattern is normalization of `this` before Python calls: pointer, reference, and plain-object receivers are all coerced to the matcher’s declared type to keep Python worker logic simpler.
