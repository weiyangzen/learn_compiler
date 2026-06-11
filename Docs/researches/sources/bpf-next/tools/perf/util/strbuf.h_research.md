# Research: sources/bpf-next/tools/perf/util/strbuf.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/strbuf.h`
- Purpose: public API and invariants for the `strbuf` helper.
- Important symbols/config: `struct strbuf`, `STRBUF_INIT`, inline helpers `strbuf_avail()`, `strbuf_setlen()`, `strbuf_addstr()`, and printf attribute annotation on `strbuf_addf()`.
- Dependencies/integration: intended as a general utility for arbitrary binary/string accumulation while preserving a trailing NUL.
- Risks/study notes: header comments matter here: callers may write directly into spare capacity only if they follow `strbuf_grow()` with `strbuf_setlen()`.
