# Research: sources/bpf-next/rust/proc-macro2/probe.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/probe.rs`
- Purpose: compile-time feature fan-out module that conditionally exposes probe submodules for unstable/stabilized `proc_macro::Span` APIs.
- Integration: imported by `wrapper.rs` to call probed functions instead of hard-linking to compiler APIs that may not exist on a given toolchain.
- Risks / study notes: the file itself is trivial; the real value is understanding which cfgs get set by the build script and how missing probes trigger degraded behavior rather than compile failure.
