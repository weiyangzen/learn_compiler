# Research: sources/bpf-next/rust/kernel/std_vendor.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/std_vendor.rs`
- Purpose: vendored kernel-adapted `dbg!` macro using `pr_info!` instead of std I/O.
- Important symbols: `dbg!()` no-arg form, single-expression form, and tuple-expansion form.
- Integration/risk/study notes: behavior intentionally mirrors std’s lifetime-preserving `match` pattern and moves values by default. Suitable for transient debugging only; output format is not stable and should not be committed as production logging.
