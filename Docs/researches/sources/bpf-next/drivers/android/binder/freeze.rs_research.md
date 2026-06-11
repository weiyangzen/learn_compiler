# Research: sources/bpf-next/drivers/android/binder/freeze.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/freeze.rs`
- Purpose: implements per-handle freeze notification state for Binder, including registration, clearing, completion, and batched delivery of `BR_FROZEN_BINDER` / `BR_CLEAR_FREEZE_NOTIFICATION_DONE`.
- Important symbols: `FreezeCookie` keys listeners; `FreezeListener` tracks node, last reported state, pending/clearing flags, and duplicate bookkeeping; `FreezeMessage` is the queued work item implementing `DeliverToRead`.
- Dependencies: tightly coupled to `Process::node_refs`, `Node::add_freeze_listener` / `remove_freeze_listener`, `Thread`, `BinderReturnWriter`, and `defs::*` Binder protocol structs/codes.
- Integration role: `Process::{request_freeze_notif, freeze_notif_done, clear_freeze_notif}` mutate the listener RB-tree; `prepare_freeze_messages` snapshots current node listeners into a send batch used by freeze/unfreeze ioctls in `process.rs`.
- Risks: listener state is subtle because duplicates are allowed only for the same node after clear; `is_pending`, `is_clearing`, `num_pending_duplicates`, and `num_cleared_duplicates` encode a multi-step userspace protocol that is easy to break with reordering.
- Study notes: `FreezeMessage::do_work` is the core state machine; note the deliberate drop of `node_refs` lock before writing replies or pushing work, and the distinction between `is_frozen()` vs `is_fully_frozen()` in process freeze state.
