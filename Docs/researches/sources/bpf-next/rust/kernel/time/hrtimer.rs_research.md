# Research: sources/bpf-next/rust/kernel/time/hrtimer.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/time/hrtimer.rs`
Purpose: intrusive high-resolution timer framework with typed expiry modes, callback plumbing, and safe/unsafe handle models. Important symbols: `HrTimer<T>`, `HrTimerPointer`/`UnsafeHrTimerPointer`/`ScopedHrTimerPointer`, `HrTimerCallback`, `HrTimerHandle`, `HasHrTimer`, `HrTimerMode` and its absolute/relative/pinned/soft/hard variants, `HrTimerCallbackContext`, and `impl_has_hr_timer!`; dependencies are `ClockSource`, `Instant`, `Delta`, `Opaque`, pin-init, and C `hrtimer_*` APIs. Integration role: core reusable timer subsystem for boxed, pinned-reference, mutable-pinned, and `Arc`-owned timer-bearing objects without allocation at start time. Risks/study notes: lifetime soundness is pushed into pointer/handle traits and their drop semantics; `raw_cancel/raw_forward` are safety-critical escape hatches; `expires()` is intentionally a racy `READ_ONCE`-style snapshot, and callback context is the privileged route for timer mutation while running.
