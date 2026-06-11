# Research: sources/bpf-next/drivers/android/binder/node.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/node.rs`
- Purpose: defines Binder nodes, node-owned refcount state, async transaction serialization, death notifications, and freeze-listener attachment points.
- Important symbols: `DeliveryState` decides whether node work is pushed directly or via wrapper; `CountState` tracks local counts vs whether userspace was informed; `NodeInner` holds refcounts, `oneway_todo`, `death_list`, `freeze_list`, and `refs`; `NODE_LAYOUT` exports field offsets to C.
- Important types: `Node` is the main owned Binder object; `NodeRef` models a foreign process or allocation holding refs to a node; `NodeDeath` is a queued death-notification work item with its own internal state machine.
- Dependencies: uses `Process`/`ProcessInner` locking, `Thread`, `Transaction`, `CritIncrWrapper`, list/rbtree kernel helpers, and Binder return codes.
- Integration role: `Process` creates/finds `Node`s, updates counts through `Node::{update_refcount_locked,incr_refcount_allow_zero2one}`, stores per-process `NodeRefInfo`, and relies on `Node::submit_oneway` / `pending_oneway_finished` for async ordering.
- Risks: zero-to-one strong/weak increments are correctness-sensitive; the wrapper path exists specifically to prevent delivery to the wrong thread. Unsafe list removal/insertion invariants around `refs` and death lists must hold. `do_work_locked` mixes refcount transitions, node removal, and user-visible notifications.
- Study notes: read `Node::do_work_locked` together with `DeliveryState`; then read `NodeRef::update` and `NodeDeath::{set_cleared,set_dead,do_work}` to understand how ref lifecycle and death-notification protocol interact.
