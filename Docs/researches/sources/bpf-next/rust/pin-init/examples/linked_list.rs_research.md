# Research: sources/bpf-next/rust/pin-init/examples/linked_list.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/examples/linked_list.rs`
Intrusive circular doubly linked list example built with `#[pin_data]`, `PinnedDrop`, raw pointers, and `Cell<NonNull<ListHead>>`; `ListHead` is the node/sentinel and `Link` is the interior pointer cell. It integrates as the wait-list substrate for later mutex examples, with risks centered on unsafe pointer invariants, self-referential pinning assumptions, and drop-based unlinking correctness.
