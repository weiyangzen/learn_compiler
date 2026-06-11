# Research: sources/bpf-next/rust/kernel/sync/poll.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/poll.rs`
Purpose: adapts `CondVar` for `poll_table`/epoll registration. Important symbols: `new_poll_condvar!`, `PollTable::from_raw/register_wait`, `PollCondVar`, `Deref<Target = CondVar>`, and the pinned drop hook calling `__wake_up_pollfree` then `synchronize_rcu()`. Integration role: lets file poll implementations expose condition-variable wakeups safely to poll/epoll users. Risks/study notes: destructor ordering is critical; the file explicitly documents the RCU grace-period requirement to keep `wait_queue_head` valid after unregistering poll waiters.
