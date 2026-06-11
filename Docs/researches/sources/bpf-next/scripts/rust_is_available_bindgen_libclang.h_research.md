# Research: sources/bpf-next/scripts/rust_is_available_bindgen_libclang.h

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rust_is_available_bindgen_libclang.h`
Single-purpose header that emits `__clang_version__` via `#pragma message` so `rust_is_available.sh` can learn the `libclang` version used by `bindgen`. It is purely probe infrastructure.
