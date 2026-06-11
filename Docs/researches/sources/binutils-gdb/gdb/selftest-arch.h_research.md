# Research: sources/binutils-gdb/gdb/selftest-arch.h

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/selftest-arch.h`
Purpose: public interface for per-architecture selftest registration.

Important symbols: `self_test_foreach_arch_function` typedef defines the callback signature; `register_test_foreach_arch` exposes the lazy generator registration; `selftest_skip_warning_arch` exposes the warning-suppression helper.

Dependencies: forward use of `struct gdbarch` and `std::string`; implementation lives in `selftest-arch.c`.

Integration role: lets other selftest units declare “run this test for every architecture GDB supports” without duplicating enumeration logic.

Risks: the header does not include `<string>`, so consumers rely on transitive includes; this is common in GDB but brittle.

Study notes: very small API surface; pair it directly with `selftest-arch.c`.
