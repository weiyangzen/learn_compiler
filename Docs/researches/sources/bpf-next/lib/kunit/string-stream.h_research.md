# Research: sources/bpf-next/lib/kunit/string-stream.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/string-stream.h`
- Purpose: public/internal interface for `string_stream`, including fragment and stream structure layout.
- Important symbols/configuration: `struct string_stream_fragment`, `struct string_stream`, APIs for managed/unmanaged allocation, add/vadd, clear/get/append, `string_stream_destroy()`, and inline `string_stream_set_append_newlines()`.
- Dependencies/integration: relies on kernel `spinlock`, `types`, `stdarg`; included by KUnit internals and tests.
- Risks/study notes: the visible declaration includes `free_string_stream()` but this subset only shows `string_stream_destroy()` / `kunit_free_string_stream()`, so the header surface is wider than the visible implementation.
