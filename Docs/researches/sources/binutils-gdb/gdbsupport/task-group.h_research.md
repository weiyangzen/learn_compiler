# Research: sources/binutils-gdb/gdbsupport/task-group.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/task-group.h`
Purpose: facade API for batching tasks onto the global thread pool with a completion callback.

Key symbols: `task_group(std::function<void()>&& done)`, `add_task`, `start`, hidden `impl`.

Dependencies/integration: thin wrapper around heap-allocated implementation shared with running tasks.

Risks/study notes: one-shot object: tasks must be added before `start`, and `start` resets `m_task`.
