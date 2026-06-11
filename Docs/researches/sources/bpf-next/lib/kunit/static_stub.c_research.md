# Research: sources/bpf-next/lib/kunit/static_stub.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/static_stub.c`
- Purpose: implements KUnit “static stub” redirection by storing per-test `(real_fn_addr, replacement_addr)` mappings as managed resources.
- Important symbols/configuration: `struct kunit_static_stub_ctx`, `__kunit_get_static_stub_address_impl()`, `kunit_deactivate_static_stub()`, `__kunit_activate_static_stub()`.
- Dependencies/integration: built on KUnit resources and used by call sites through `KUNIT_STATIC_STUB_REDIRECT(...)` hooks from `kunit/static_stub.h` / `hooks-impl.h`.
- Risks/study notes: stubs are keyed only by real function address within one `struct kunit`; activating again updates the existing mapping in place, and passing `NULL` replacement is treated as deactivation.
