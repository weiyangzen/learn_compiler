# Research: sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Context.pm

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Context.pm`
- Purpose: Perl module loader/export wrapper for the XS context helpers.
- Important symbols: exports `common_pc`, `common_flags`, `common_lock_depth`; `XSLoader::load`.
- Dependencies: the compiled `Perf::Trace::Context` XS shared object.
- Integration role: user-facing Perl namespace consumed by perf Perl scripts.
- Risks: no fallback if XS module fails to load; exports are global by default.
- Study notes: API is intentionally tiny and maps 1:1 to the generated XS functions.
