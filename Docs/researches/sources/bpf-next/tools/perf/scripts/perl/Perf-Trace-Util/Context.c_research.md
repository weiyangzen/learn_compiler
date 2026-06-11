# Research: sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/Context.c

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/Perf-Trace-Util/Context.c`
- Purpose: generated Perl XS glue exposing selected `trace-event` context helpers to Perl perf scripts.
- Important symbols: XS wrappers for `common_pc`, `common_flags`, `common_lock_depth`; `boot_Perf__Trace__Context`.
- Dependencies: Perl XS headers and `../../../util/trace-event.h`; generated from `Context.xs`.
- Integration role: low-level native bridge used by Perl tracing scripts through `Perf::Trace::Context`.
- Risks: generated file should not be edited manually; pointer comes from Perl scalar integer conversion, so correctness depends on caller/runtime discipline.
- Study notes: small surface area mirrors the minimal common-field helpers used by example scripts.
