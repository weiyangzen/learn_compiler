# Research: sources/bpf-next/include/linux/sched/task_stack.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/task_stack.h`
Purpose: kernel task-stack access and lifetime helpers. It abstracts stack location, end-of-stack detection, optional stack refcounting, and debug helpers.
Key symbols: `task_stack_page()`, `setup_thread_stack()`, `end_of_stack()`, `try_get_task_stack()`, `put_task_stack()`, `task_stack_end_corrupted()`, `object_is_on_stack()`, `stack_not_used()`, `set_task_stack_end_magic()`, `kstack_end()`.
Integration / risks / study notes: semantics differ materially depending on `CONFIG_THREAD_INFO_IN_TASK`; non-current task stack access may require a refcount pin. Stack corruption checks rely on `STACK_END_MAGIC`, so tooling around stack validation should use these helpers rather than layout assumptions.
