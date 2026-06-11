# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/fw/r570_144/bindings.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw/r570_144/bindings.rs`
Large bindgen-generated firmware ABI surface. Visible content includes protocol constants, message function/event IDs, `GspSystemInfo`, `GspStaticConfigInfo_t`, WPR metadata, registry table structs, message queue structs, RPC headers, and sequencer command/payload layouts.

It integrates as the raw on-wire/in-memory contract used by `commands.rs`, the command queue, and the sequencer. Main risks are typical generated-ABI hazards: unions, flexible-array stand-ins, explicit padding, zero-init defaults for complex structs, and the need for higher layers to perform all bounds/version validation before interpreting raw bytes.
