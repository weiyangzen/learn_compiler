# Research: sources/bpf-next/lib/kunit/string-stream.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/string-stream.c`
- Purpose: fragment-based string builder used by KUnit logging and assertion formatting.
- Important symbols/configuration: `alloc_string_stream_fragment()`, `string_stream_vadd()`, `string_stream_add()`, `string_stream_clear()`, `string_stream_get_string()`, `string_stream_append()`, `alloc_string_stream()`, `string_stream_destroy()`, `kunit_alloc_string_stream()`, `kunit_free_string_stream()`.
- Dependencies/integration: uses `list_head`, `spinlock_t`, slab allocators, KUnit actions, and static-stub redirection in `string_stream_destroy()`.
- Risks/study notes: `string_stream_append()` calls `string_stream_add(stream, other_content)` and therefore treats concatenated content as a format string; any `%` bytes in `other_content` would be interpreted by `vsnprintf`. Also `stream->length` is read outside the lock in `string_stream_get_string()`.
