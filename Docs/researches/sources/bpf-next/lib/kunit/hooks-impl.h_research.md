# Research: sources/bpf-next/lib/kunit/hooks-impl.h

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kunit/hooks-impl.h`
- Purpose: internal declarations and installer for KUnit hook-function implementations exposed through `struct kunit_hooks_table`.
- Important symbols/config: declares `__kunit_fail_current_test_impl()` and `__kunit_get_static_stub_address_impl()`, and `kunit_install_hooks()` that assigns global hook pointers.
- Dependencies: `kunit/test-bug.h` hook table definitions.
- Integration role: indirection layer letting always-built hook storage point at framework-provided implementations when KUnit proper is present.
- Risks: until installed, hook pointers may be unset; callers must tolerate that contract from the wider framework.
- Study notes: header holds the installer inline rather than in a C file.
