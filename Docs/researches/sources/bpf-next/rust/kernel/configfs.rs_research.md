# Research: sources/bpf-next/rust/kernel/configfs.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/configfs.rs`
Purpose: large Rust abstraction layer for configfs subsystems, groups, attributes, and static attribute table generation.
Important symbols: `Subsystem<Data>`, `Group<Data>`, unsafe `HasGroup<Data>`, `GroupOperations`, `AttributeOperations`, `Attribute`, `AttributeList`, `ItemType`, and the `configfs_attrs!` macro that generates static attribute objects/list/type descriptors.
Dependencies/integration: wraps configfs C callbacks for `make_group`, `drop_item`, `show`, `store`, registration/unregistration, and item release; integrates with `Arc`, pin-init, `ThisModule`, `PAGE_SIZE`, and C item/group type tables.
Risks/study notes: the file is heavy on pointer recovery via `container_of!`, root-vs-child group distinction, and ownership transfer through `Arc::into_raw`/`Arc::from_raw`. The macro-generated static state is central: studying `configfs_attrs!` expansion is necessary to understand how attribute IDs map to `AttributeOperations` impls.
