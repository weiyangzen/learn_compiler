# Research: sources/bpf-next/tools/bpf/bpftool/json_writer.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/json_writer.c`
- Purpose: minimal streaming JSON emitter that manages commas, nesting, optional pretty-printing, and primitive/value helpers.
- Important symbols: opaque `struct json_writer`, `jsonw_new()`, `jsonw_destroy()`, `jsonw_name()`, `jsonw_start/end_object()`, `jsonw_start/end_array()`, and typed field/value helpers.
- Dependencies: standard I/O and formatting only; no external JSON library.
- Integration role: foundational output layer used across bpftool commands for `--json` and `--pretty`.
- Risks: string escaping is limited to common C escapes and explicitly does not emit Unicode escapes; `jsonw_destroy()`/`jsonw_reset()` assert `depth == 0`, so callers must close all structures correctly; `jsonw_vprintf_enquote()` does not escape formatted content beyond surrounding quotes.
- Study notes: separator management is centralized in `jsonw_eor()`; pretty formatting is newline+indent only and intentionally simple.
