# Research: sources/bpf-next/rust/kernel/xarray.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/kernel/xarray.rs`
Safe Rust wrapper over Linux `xarray` for sparse index-to-owned-object storage, parameterized by `T: ForeignOwnable`; key pieces are `XArray`, lock `Guard`, `AllocKind`, and `Guard::store/get/get_mut/remove`. It depends on kernel `bindings`, `alloc::Flags`, `Opaque`, and pin-init support; integration-wise it is a kernel-side ownership/locking façade over C `xarray`, with risks around FFI invariants (`T::into_foreign` / `from_foreign`), 4-byte pointer alignment, and the fact that `store` may drop/reacquire the lock during allocation.
