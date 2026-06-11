# Research: sources/bpf-next/rust/syn/drops.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/drops.rs`
- Purpose: tiny utility for storing values with statically guaranteed trivial drop behavior inside `ManuallyDrop`, avoiding destructor overhead/constraints.
- Important symbols: `NoDrop<T>(ManuallyDrop<T>)`, `NoDrop::new` requiring `T: TrivialDrop`, and the marker trait `TrivialDrop` with handwritten impls for iterator/reference iterator types.
- Dependencies/configuration: standard library only; no feature gates here.
- Integration role: internal low-level helper likely used where Syn needs self-referential-ish or optimized iterator storage without running destructors.
- Risks: safety relies entirely on `TrivialDrop` being implemented only for truly no-drop types; because the trait is local and manual, adding impls incorrectly would be unsound in intent even if not `unsafe` at the call site.
- Study notes: the test verifies `needs_drop` for every blessed type, which is the key contract this file enforces.
