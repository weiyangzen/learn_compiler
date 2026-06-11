# Research: sources/bpf-next/tools/perf/util/demangle-rust-v0.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/demangle-rust-v0.h`
- Purpose: public API for Rust demangling, separating parse (`rust_demangle_demangle`) from render (`rust_demangle_display_demangle`).
- Key pieces: `overflow_status`, `enum demangle_style`, and `struct demangle` store style, mangled slice, original string, and preserved suffix.
- Dependencies/integration: meant to be embedded by perf callers that want to cache parse results before formatting, including alternate Rust-style formatting.
- Risks/study notes: the header exposes `bool` in prototypes but does not include `<stdbool.h>` itself; comments document output-growth and exponential worst-case behavior, which matters for callers choosing buffer limits.
