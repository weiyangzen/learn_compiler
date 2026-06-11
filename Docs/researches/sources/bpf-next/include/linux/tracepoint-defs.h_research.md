# Research: sources/bpf-next/include/linux/tracepoint-defs.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tracepoint-defs.h`
- Purpose: minimal tracepoint type definitions for code that should not pull in full tracepoint machinery.
- Important symbols/configuration: `struct tracepoint`, `tracepoint_func`, `tracepoint_ext`, flag-print mapping structs, `tracepoint_ptr_t` relocation abstraction, `struct bpf_raw_event_map`, `DECLARE_TRACEPOINT`, and `tracepoint_enabled()`.
- Dependencies: atomics, static keys, optional prel32 relocation support.
- Integration role: shared low-level metadata for tracepoint declaration, static-key gating, BPF raw tracepoint mapping, and header-safe enable checks.
- Risks: direct tracepoint calling from headers is discouraged; consumers should only use `tracepoint_enabled()` and out-of-line wrappers to avoid code bloat and side effects.
- Study notes: `tracepoint_enabled(tp)` compiles to a static-branch test only when `CONFIG_TRACEPOINTS` is enabled.
