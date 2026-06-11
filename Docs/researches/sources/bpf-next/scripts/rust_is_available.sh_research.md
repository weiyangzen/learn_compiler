# Research: sources/bpf-next/scripts/rust_is_available.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rust_is_available.sh`
Comprehensive Rust toolchain gate for Kbuild: validates env vars, probes `rustc`, `bindgen`, `libclang`, compares versions against `min-tool-version.sh`, checks Clang/libclang consistency, and verifies presence of Rust `core` sources. Important helpers are `get_canonical_version`, the doc/kbuild error printers, and the exit trap that always points users to docs on failure/warning; integration is high because it defines whether Rust support is enabled, and the main risk is brittle parsing of external tool output.
