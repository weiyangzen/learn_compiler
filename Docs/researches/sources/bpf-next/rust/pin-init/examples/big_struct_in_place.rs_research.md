# Research: sources/bpf-next/rust/pin-init/examples/big_struct_in_place.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/examples/big_struct_in_place.rs`
Demonstration that `pin_init`/`init_zeroed` can build a >1 GiB struct directly in heap storage without stack overflow, including nested initializer `ManagedBuf::new()`. It depends on the public `pin_init` crate API and `Box::init`; study note is that the example’s value is specifically in showing in-place construction of very large aggregates.
