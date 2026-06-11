# Research: sources/bpf-next/include/linux/sched/task.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/task.h`
Purpose: task lifetime / fork / exit interface layer. It defines `kernel_clone_args`, lifecycle entry points, task refcount helpers, task locking helpers, and init-task globals.
Key symbols: `kernel_clone_args`, `tasklist_lock`, `init_task`, `sched_fork()/sched_post_fork()/sched_dead()`, `copy_process()`, `kernel_clone()`, `kernel_thread()`, `get_task_struct()/put_task_struct()`, `task_lock()/task_unlock()`, `task_stack_vm_area()`.
Integration / risks / study notes: `put_task_struct()` always defers final free through RCU here, with comments explaining RT/PI-safety and shared `->rcu` usage constraints. `kernel_clone_args` is the key internal clone ABI; flags and optional fields here drive how new tasks are instantiated.
