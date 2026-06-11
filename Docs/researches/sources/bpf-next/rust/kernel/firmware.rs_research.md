# Research: sources/bpf-next/rust/kernel/firmware.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/firmware.rs`
- Purpose: safe ownership wrapper for `struct firmware` plus compile-time `.modinfo` firmware entry generation.
- Important symbols: `Firmware::{request,request_nowarn,size,data}`, private `FwFunc`; `module_firmware!` macro; `ModInfoBuilder<N>` const builder.
- Dependencies/integration: wraps `request_firmware`-family C APIs and `release_firmware`; the macro feeds module metadata into the linker `.modinfo` section.
- Risks/study notes: `request_internal` trusts nonzero return semantics and then assumes `fw` is initialized; `ModInfoBuilder` enforces a strict build-length contract and uses `build_error!` for const-time misuse like calling `push` before `new_entry`.
