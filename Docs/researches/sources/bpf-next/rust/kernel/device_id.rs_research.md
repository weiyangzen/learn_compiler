# Research: sources/bpf-next/rust/kernel/device_id.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/device_id.rs`
- Purpose: generic infrastructure for zero-terminated bus/subsystem device-ID tables with optional per-entry context storage.
- Important symbols/config: unsafe `RawDeviceId` requires layout-compatibility with a raw C ID type; `RawDeviceIdIndex` adds a byte offset for writing an index/context field; `IdArray<T, U, N>` stores both raw IDs and parallel Rust metadata, with a zeroed sentinel via `RawIdArray`.
- Dependencies: only `MaybeUninit` and core memory primitives; consumers are bus-specific ID wrappers and `driver::Adapter` matching logic.
- Integration role: compile-time-safe builder for driver ID tables and modpost-visible exported aliases via `module_device_table!`.
- Risks/study notes: `IdArray::build` uses `transmute_copy`, raw byte offset writes, and `mem::forget(ids)`, so layout mistakes in `RawDeviceId`/`RawDeviceIdIndex` are catastrophic; `IdTable::as_ptr` returns a pointer with provenance covering the sentinel, which is why it casts from `self` rather than `ids.as_ptr()`.
