# Research: sources/bpftrace/src/probe_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/probe_types.h`
Purpose: declares the canonical probe-type enum, the user-facing alias table, and the runtime `Probe` metadata structure. Important symbols/configuration: `ProbeType`, `ProbeItem`, `PROBE_LIST` aliases/show flags, conversion helpers, and `Probe` fields for attach path, offsets, watchpoints, iterator pinning, BPF program IDs, and serialization. Dependencies: cereal access, standard containers, and POSIX types. Integration: this is the shared schema connecting parsing, listing, resource tracking, and runtime probe setup. Risks/study notes: `PROBE_LIST` is the single source of truth for probe naming/aliasing, while `Probe::serialize()` omits some in-memory fields (`need_expansion`, `ns`? no, included; e.g. `bpf_prog_id`, `is_session`) so serialized state intentionally or accidentally drops part of the live object state.
