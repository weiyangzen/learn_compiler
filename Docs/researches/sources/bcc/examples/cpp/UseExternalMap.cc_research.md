# Research: sources/bcc/examples/cpp/UseExternalMap.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/UseExternalMap.cc`
- Purpose: shows how BCC C++ can consume a map created externally to the BPF object, similar to a pinned map workflow.
- Important symbols/deps: userspace creates an array map with `bcc_create_map`, injects it into a custom `TableStorage` as `control`, then loads BPF that declares `BPF_TABLE("extern", ...)`; tracing logic on `sched:sched_switch` only counts when `control[0] == 1`.
- Integration/risk/study: valuable integration example for non-self-owned maps; the key concept is pre-populating `TableStorage` so BCC resolves the external map name during `init()`.
