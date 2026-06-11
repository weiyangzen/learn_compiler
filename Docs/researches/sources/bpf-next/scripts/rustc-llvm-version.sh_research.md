# Research: sources/bpf-next/scripts/rustc-llvm-version.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rustc-llvm-version.sh`
Parses `rustc --version --verbose` and emits the embedded LLVM version in canonical numeric form. It is a lightweight probe script; the main fragility is dependence on `rustc`’s verbose output layout.
