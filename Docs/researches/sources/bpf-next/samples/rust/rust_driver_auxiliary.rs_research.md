# Research: sources/bpf-next/samples/rust/rust_driver_auxiliary.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_driver_auxiliary.rs`
- Purpose / key symbols: combined PCI parent driver plus auxiliary child-driver sample; `ParentDriver` registers two auxiliary devices, `AuxiliaryDriver` matches them by module/auxiliary name, and `connect` demonstrates recovering the bound PCI parent and its private data.
- Dependencies / integration / risks / study notes: depends on PCI, auxiliary bus, driver registration, `Devres`, and runtime type identity; integration role is specifically cross-bus composition: one PCI function spawns two auxiliary children that another Rust driver instance binds to; study note is that the interesting part is not hardware I/O but ownership and drvdata handoff across the parent/child bus boundary.
