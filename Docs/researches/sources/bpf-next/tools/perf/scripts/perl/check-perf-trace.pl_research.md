# Research: sources/bpf-next/tools/perf/scripts/perl/check-perf-trace.pl

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/perl/check-perf-trace.pl`
- Purpose: self-test/example Perl perf script exercising begin/end hooks, formatted fields, context helpers, and unhandled-event tracking.
- Important symbols: handlers for `irq::softirq_entry`, `kmem::kmalloc`, `trace_begin`, `trace_end`, `trace_unhandled`, plus `print_uncommon`.
- Dependencies: `Perf::Trace::Core`, `Perf::Trace::Context`, `Perf::Trace::Util`; expects perf script-generated handler invocation conventions.
- Integration role: sanity-check coverage for Perl scripting support in perf.
- Risks: output-oriented test only; correctness depends on external trace data containing the named events and predefined symbolic/flag metadata.
- Study notes: useful reference for Perl handler signatures and the `context` helper usage pattern.
