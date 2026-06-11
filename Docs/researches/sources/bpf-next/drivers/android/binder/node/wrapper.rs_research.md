# Research: sources/bpf-next/drivers/android/binder/node/wrapper.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/node/wrapper.rs`
- Purpose: provides a dedicated queued work wrapper for strong zero-to-one refcount increments when direct node scheduling would race with already queued node work.
- Important symbols: `CritIncrWrapper` preallocates a `UniqueArc<MaybeUninit<...>>`; `NodeWrapper` holds `DArc<Node>` and implements `DeliverToRead`.
- Dependencies: depends on `Node::do_work_locked` and `NodeInner.delivery_state`; used from `Node::incr_refcount_allow_zero2one_with_wrapper` and `Process::get_node`.
- Integration role: preserves thread affinity for critical strong increments without mutating the `Node` list membership rules; wrapper and raw node pushes coexist but wrapper has precedence.
- Risks: correctness depends on `delivery_state` assertions staying aligned with `node.rs`; if state bits drift, wrapper/node double-delivery or lost acquire notifications are possible.
- Study notes: this file is small but central to the “critical increment” design described in `node.rs`; compare its `do_work` state clearing with `Node::do_work`.
