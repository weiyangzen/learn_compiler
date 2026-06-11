# Research: sources/bpf-next/drivers/android/binder/context.rs

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/context.rs`
- Purpose: Rust-side Binder context registry and context-manager tracking for distinct Binder namespaces/devices such as `/dev/binder`.
- Important symbols:
  - Global `CONTEXTS: Mutex<ContextList>` stores all registered Binder contexts.
  - `Context` holds `name` and a pinned `manager: Mutex<Manager>`.
  - `Manager` tracks `node` (context manager node), `uid` (sticky UID check), and `all_procs`.
  - Key methods: `new`, `deregister`, `register_process`, `deregister_process`, `set_manager_node`, `unset_manager_node`, `get_manager_node`, `for_each_proc`, `get_all_procs`, `get_procs_with_pid`.
- Dependencies visible here: kernel Rust `Arc`, `Mutex`, `CString`, `Kuid`, LSM `security::binder_set_context_mgr`, and local Binder `NodeRef`, `Process`, `BinderError`.
- Integration role:
  - Central authority for per-context process membership and for enforcing the single context-manager invariant plus the “same euid if reset” rule.
  - Provides the process enumeration hooks needed by higher-level Binder control features such as freezer-style operations or debug/state walks.
- Risks:
  - `all_procs` is a growable vector protected by one mutex; large process churn could make registration/removal scans expensive.
  - `for_each_proc` runs the callback while holding the manager lock, so any callback that tries to re-enter context management would be risky.
  - `deregister_process` has manual capacity-shrink heuristics; harmless, but it introduces allocator churn concerns under oscillating workloads.
- Study notes:
  - This file maps closely to the C driver’s `binder_context` and global `binder_procs` bookkeeping, but with a stronger ownership model and explicit context registry.
