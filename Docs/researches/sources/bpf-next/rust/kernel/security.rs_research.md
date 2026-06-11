# Research: sources/bpf-next/rust/kernel/security.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/security.rs`
- Purpose: thin wrappers around LSM hooks for Binder security decisions plus an owned security-context handle.
- Important symbols: `binder_set_context_mgr`, `binder_transaction`, `binder_transfer_binder`, `binder_transfer_file`, and `SecurityCtx` with `from_secid`, `as_bytes`, `Drop`.
- Integration/risk/study notes: direct FFI to `security_*` hooks with Rust lifetime/refcount wrappers (`Credential`, `File`) supplying validity. `SecurityCtx` owns an `lsm_context` that must be released exactly once; null context pointer with zero length is handled explicitly.
