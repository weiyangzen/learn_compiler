# Research: sources/bpf-next/tools/perf/util/demangle-rust-v0.c

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/demangle-rust-v0.c`
- Purpose: C port of `rustc-demangle` for perf, handling both Rust v0 (`_R...`) and legacy (`_ZN...E`) symbol formats and converting them into printable names.
- Key pieces: `rust_demangle_demangle()` selects style and strips ThinLTO `.llvm.<hex>` suffixes; `parser`/`printer` implement recursive decode with `MAX_DEPTH`; `punycode_decode()`, `display_ident()`, `nibbles_to_string()`, and `printer_print_*()` cover identifiers, constants, types, lifetimes, dyn traits, and backrefs.
- Dependencies/integration: only libc + `demangle-rust-v0.h`; intended as an upstream-synced utility used by perf symbol formatting paths.
- Risks/study notes: unicode helpers are intentionally incomplete, so some printable chars are escaped conservatively; recursion/backref handling is bounded but still complex; header docs mention `MAX_DEPTH` 300 while this file uses 500; output sizing relies on `OVERFLOW_MARGIN` and “print-to-NULL” dry runs to validate syntax.
