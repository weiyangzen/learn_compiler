# Research: sources/bpf-next/mm/kasan/kasan_test_rust.rs

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/kasan_test_rust.rs`
Minimal Rust helper used by the KUnit suite to verify Rust code is sanitized by KASAN. It allocates a `KVec<u8>`, stores a pointer into the buffer, drops the vector, and dereferences the stale pointer in `kasan_test_rust_uaf()`.

Important details are the exported `#[no_mangle] extern "C"` ABI and use of `kernel::prelude::*`. Integration role is narrow but valuable: it gives the C KUnit suite a callable Rust UAF primitive to validate Rust-side instrumentation.

Risk is intentional UB for testing; otherwise the file is straightforward. Study note: this is purely a cross-language smoke test, not a general Rust KASAN runtime component.
