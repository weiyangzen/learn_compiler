# Research: sources/bpf-next/scripts/rust_is_available_test.py

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rust_is_available_test.py`
Unit test suite for `rust_is_available.sh` that synthesizes fake `rustc`, `bindgen`, and `clang` executables, then asserts return codes and stderr behavior across many success/failure cases. The most important test utilities are `generate_*`, `run_script`, and the default-version bootstrap from the repository’s own scripts; it tightly validates parsing behavior, so changing shell output wording can require coordinated test updates.
