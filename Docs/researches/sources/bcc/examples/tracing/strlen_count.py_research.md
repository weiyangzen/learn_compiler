# Research: sources/bcc/examples/tracing/strlen_count.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/strlen_count.py`
Purpose: counts observed `strlen()` input strings system-wide by attaching a uprobe to libc `strlen` entry and incrementing a hash keyed by the first 80 bytes of the user string. Output is a frequency table printed on Ctrl-C.

Important symbols/configuration: `struct key_t { char c[80]; }` is the aggregation key; `counts.lookup_or_try_init()` implements explicit increment logic. The uprobe attaches with `name="c", sym="strlen"`.

Dependencies/integration/risk/study notes: depends on libc symbol resolution through BCC’s `"c"` shorthand and only captures a prefix of long strings. Hash keys are raw buffers, so truncated or non-null-terminated inputs can coalesce unexpectedly.
