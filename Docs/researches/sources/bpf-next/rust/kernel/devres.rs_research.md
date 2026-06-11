# Research: sources/bpf-next/rust/kernel/devres.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/devres.rs`
- Purpose: wraps kernel devres around a revocable Rust resource so device-bound resources are revoked on unbind and also cleaned up on normal Rust drop.
- Important symbols/config: `Devres<T>` holds `ARef<Device>` plus `Arc<Inner<T>>`; `Inner<T>` embeds `devres_node` and `Revocable<T>`; `new` pins and registers the node, taking an extra `Arc` ref for C-owned lifetime; drop path revokes data and tries to remove the node early.
- Dependencies: bound `Device`, `Revocable`, `Arc`, `ARef`, RCU guards, `ForeignOwnable`, raw devres bindings wrapped in `base` `#[inline(never)]` helpers.
- Integration role: subsystem building block for device-tied Rust resources; also provides `register_foreign`/`register` helpers for “run Drop on unbind” patterns without exposing full `Devres<T>`.
- Risks/study notes: correctness depends on exact ownership accounting between Rust `Arc` refs and the C devres list; `access(&Device<Bound>)` proves non-revocation by pointer equality on the same bound device; comments note monomorphization/export issues as the reason for the `base` wrapper layer.
