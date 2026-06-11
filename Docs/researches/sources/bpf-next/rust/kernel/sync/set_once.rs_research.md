# Research: sources/bpf-next/rust/kernel/sync/set_once.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/set_once.rs`
Purpose: thread-safe single-assignment container with lock-free publication. Important symbols: `SetOnce<T>`, state machine in `init: Atomic<u32>` (`0` empty, `1` exclusive init, `2` published), `new`, `as_ref`, `populate`, `copy`, and `Drop`; dependencies are local atomics with `Acquire/Release/Relaxed`, `UnsafeCell`, and `MaybeUninit`. Integration role: lightweight once-set storage for values that never change after first successful initialization. Risks/study notes: correctness relies entirely on the documented three-state invariant and acquire/release pairing; failed `populate` drops the passed value immediately and does not expose why initialization already happened.
