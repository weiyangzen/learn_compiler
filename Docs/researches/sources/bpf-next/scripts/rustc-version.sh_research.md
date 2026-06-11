# Research: sources/bpf-next/scripts/rustc-version.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rustc-version.sh`
Parses `rustc --version` and returns a canonical numeric Rust version, using a 7-digit scale to accommodate `1.100.0+`. It is shared-version plumbing for build checks, with the same output-format fragility as the other version helpers.
