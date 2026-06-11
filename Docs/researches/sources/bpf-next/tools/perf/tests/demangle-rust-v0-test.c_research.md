# Research: sources/bpf-next/tools/perf/tests/demangle-rust-v0-test.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/demangle-rust-v0-test.c`
- Purpose: regression tests for Rust v0 symbol demangling across traits, closures, generics, lifetimes, arrays, and statics.
- Important symbols/config: substantial table of mangled-to-human-readable expectations run through `dso__demangle_sym()`.
- Dependencies/integration: shares the symbol demangling API used by the other language tests.
- Risks/study notes: this file is mostly corpus coverage; it is the best visible source here for what perf expects from its Rust demangler.
