# Research: sources/bpf-next/include/linux/radix-tree.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/radix-tree.h`
Legacy radix-tree API shim over `xarray`, kept for unconverted subsystems. Key pieces are the type aliases, internal-entry encoding, iterator API/macros, preload support, and the long synchronization contract documenting which lookups are RCU-safe; the major risk is misuse of lockless lookup semantics, especially forgetting `rcu_read_lock()` or not handling internal/retry entries.
