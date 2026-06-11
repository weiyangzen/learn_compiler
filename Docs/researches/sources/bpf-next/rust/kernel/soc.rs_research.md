# Research: sources/bpf-next/rust/kernel/soc.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/soc.rs`
- Purpose: wrapper for `soc_device_register` / `soc_device_unregister`, exposing sysfs SoC identity attributes.
- Important symbols: `Attributes`, internal `BuiltAttributes`, `Registration::new`, `PinnedDrop`; attribute strings are stored as `CString` and converted to raw C pointers.
- Integration/risk/study notes: pinning matters because C keeps pointers into the backing `CString`s; `Registration` owns both backing storage and returned `soc_device*`. Main risk is lifetime invalidation if attribute backing moved or dropped before unregister, which the pinned layout is designed to prevent.
