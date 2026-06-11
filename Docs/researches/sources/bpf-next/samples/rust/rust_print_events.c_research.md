# Research: sources/bpf-next/samples/rust/rust_print_events.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_print_events.c`
- Purpose / key symbols: C companion file that defines `CREATE_TRACE_POINTS` and `CREATE_RUST_TRACE_POINTS` before including `<trace/events/rust_sample.h>`, causing actual tracepoint symbol generation for the Rust printing sample.
- Dependencies / integration / risks / study notes: integrates mixed-language tracepoints into `rust_print`; build sensitivity is high because only one translation unit should own the tracepoint definitions.
