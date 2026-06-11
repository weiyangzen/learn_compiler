# Research: sources/bpf-next/include/kunit/static_stub.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/static_stub.h`
- Purpose: KUnit-only function redirection mechanism for “static stubbing” inside production functions.
- Important symbols/configuration: `KUNIT_STATIC_STUB_REDIRECT(real_fn_name, args...)` checks `kunit_get_current_test()`, asks `kunit_hooks.get_static_stub_address()` for a replacement, and `return`s through it if present; `kunit_activate_static_stub()` type-checks replacement compatibility before calling `__kunit_activate_static_stub()`.
- Dependencies/integration: gated on `CONFIG_KUNIT`; depends on `kunit/test.h`, `kunit/test-bug.h`, `current->kunit_test`, and the global `kunit_hooks` dispatch table.
- Risks: the macro must appear at the start of a function and assumes returning `replacement(args)` is type-correct for that function signature; stubbed functions only redirect when executing in a KUnit context.
- Study notes: the non-KUnit build collapses the redirect macro to a no-op, preserving production code shape with minimal overhead.
