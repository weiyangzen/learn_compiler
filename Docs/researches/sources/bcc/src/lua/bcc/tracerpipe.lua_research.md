# Research: sources/bcc/src/lua/bcc/tracerpipe.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/tracerpipe.lua`
Purpose: thin class wrapper around `trace_pipe` in tracefs for consuming kernel tracing output line-by-line and parsing standard ftrace fields.

Important symbols/configuration: `TracerPipe.TRACEFS` hardcodes `/sys/kernel/debug/tracing`; `TracerPipe.fields` is the Lua pattern used by `trace_fields()` to extract `task`, `pid`, `cpu`, `flags`, timestamp, and message. `open()` lazily opens `trace_pipe`, `readline()` delegates to `file:read()`, and `trace_fields()` loops until it finds a non-`CPU:` line matching the pattern.

Dependencies/integration: depends on a global `class()` helper and on `string.starts()` from `vendor/helpers.lua`. It is an integration point between Lua userland and Linux tracing/debugfs.

Risks: no explicit mode is passed to `read()`, so behavior depends on Lua file semantics; nonblocking support only checks `self.nonblocking` after `readline()` returns falsy, but `io.open()` itself is not configured nonblocking here. Parsing is pattern-fragile against kernel trace format changes.

Study notes: the `"CPU:"` skip suggests it expects `trace_pipe` banner/noise lines intermixed with normal records. This file is intentionally minimal and leaves file descriptor mode/control to surrounding code.
