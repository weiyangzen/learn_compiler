# Research: sources/bpf-next/drivers/android/binder/deferred_close.rs

Source group: `group-001038-50d198a5b544`
Grouped report: `Docs/researches/groups/group-001038-50d198a5b544_research.md`

## `sources/bpf-next/drivers/android/binder/deferred_close.rs`
- Purpose: Rust wrapper for Binder’s deferred file-descriptor close pattern, scheduling the actual `fput` through task work so closure is safe even when `fdget`-style light references may still exist.
- Important symbols:
  - `DeferredFdCloser` owns a boxed `DeferredFdCloserInner`.
  - `DeferredFdCloserInner` contains a `callback_head` and an owned `struct file *`.
  - `close_fd` schedules task work, removes the fd with `file_close_fd`, grabs an extra file ref with `get_file`, calls `filp_close`, and hands the final ref to the future task-work callback.
  - `do_close_fd` is the task-work callback that `fput`s the retained file reference.
  - `DeferredFdCloseError` distinguishes unavailable task-work context from bad fds.
- Dependencies visible here: raw kernel bindings for task work and file lifecycle, `KBox`, allocator flags, and current-task inspection.
- Integration role:
  - This is the Rust analogue of the C driver’s `binder_deferred_fd_close` / `binder_do_fd_close`, and likely underpins allocation cleanup when freeing transactions that created close-on-free fds.
- Risks:
  - Correctness relies on ownership transfer through raw pointers and callback execution ordering; misuse would cause leaks or double `fput`.
  - `close_fd` deliberately tolerates failure after task-work scheduling, so callers must accept “best effort” cleanup behavior.
  - Kthread detection is essential; task work cannot run there.
- Study notes:
  - The safety comments are the key content here: they explain why the extra ref survives until userspace return, which is the core Binder-specific constraint.
