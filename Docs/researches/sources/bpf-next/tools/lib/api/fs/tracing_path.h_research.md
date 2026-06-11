# Research: sources/bpf-next/tools/lib/api/fs/tracing_path.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fs/tracing_path.h`
- Purpose: public tracing-path helper declarations.
- Important symbols: directory scan/open APIs, path getters/setters, `zput_events_file(ptr)` cleanup macro, error-string helper.
- Dependencies: `<linux/types.h>`, `<dirent.h>`.
- Integration role: exported interface for tracepoint path resolution in tools.
- Risks: `zput_events_file` assumes heap-allocated string from matching getter.
- Study notes: header is small; semantics mostly live in `tracing_path.c`.
