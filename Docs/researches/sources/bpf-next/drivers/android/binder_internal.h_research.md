# Research: sources/bpf-next/drivers/android/binder_internal.h

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_internal.h`
- **Purpose:** Internal binder subsystem umbrella header for devices, processes, threads, nodes, refs, transactions, stats, and work items.
- **Important symbols/config:** `binder_device`, `binderfs_info`, `binder_stats`, `binder_work`, `binder_node`, `binder_ref`, `binder_proc`, `binder_thread`, `binder_transaction`, `binder_object`.
- **Dependencies:** Binder allocator/header types, binderfs UAPI, Linux fs/mutex/refcount/types.
- **Integration role:** Defines the C-side object graph and lock/invariant documentation for the binder driver. It is the structural reference for matching Rust replacements/adapters.
- **Risks:** Lock ordering is critical (`outer` -> `node` -> `inner`), and many fields change protection domain depending on lifecycle state. Mixed Rust/C implementations must preserve these invariants.
- **Study notes:** Use this file as the map when correlating Rust `Thread`/`Transaction` with legacy C `binder_thread`/`binder_transaction`.
