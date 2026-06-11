# Research: sources/binutils-gdb/gdb/unittests/function-view-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/function-view-selftests.c`
- Purpose: exercises `gdb::function_view` and `gdb::make_function_view` with lambdas, free functions, function objects, null callables, signature adaptation, and template-dependent contexts.
- Important symbols: `call_callback_int`, `call_callback_void`, `plus_one_*`, `plus_one_int_func_obj`, `tmpl_func`, `make_fv_test_func`, `func_obj_const_op`, `func_obj_non_const_op`.
- Dependencies: `gdbsupport/function-view.h`, `gdbsupport/selftest.h`, heavy use of `static_assert`.
- Integration role: validates the non-owning callable wrapper’s reference semantics, null-state behavior, copy/nullptr constructors, and explicit helper needed when template argument deduction would not auto-wrap a callable.
- Risks/study notes: the test explicitly checks that a referenced function object is not copied (`call_count`), which is central to `function_view` semantics versus `std::function`.
