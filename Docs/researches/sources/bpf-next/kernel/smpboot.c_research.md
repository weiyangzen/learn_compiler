# Research: sources/bpf-next/kernel/smpboot.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/smpboot.c`
- Purpose: generic per-CPU thread lifecycle support for SMP hotplug, plus optional idle-thread creation/cache under `CONFIG_GENERIC_SMP_IDLE_THREAD`.
- Important symbols: per-CPU `idle_threads`; `idle_thread_get/set_boot_cpu/idle_threads_init`; `smpboot_thread_fn()` state machine; `__smpboot_create_thread()`; public registration APIs `smpboot_register_percpu_thread()` / `smpboot_unregister_percpu_thread()`.
- Dependencies/config: relies on kthread APIs, CPU hotplug locking (`cpus_read_lock()`), per-CPU storage, and `struct smp_hotplug_thread` callbacks from `<linux/smpboot.h>`.
- Integration role: this is the common engine used by subsystems like `ksoftirqd` and stopper threads to create parked per-CPU workers, unpark them on CPU online, and tear them down on unregister.
- Risks: callback sequencing is strict (`setup`/`cleanup`, `park`/`unpark`); status transitions are CPU-affine (`BUG_ON(td->cpu != smp_processor_id())`); registration failure mid-loop requires destroy cleanup; `selfparking` threads must manage park state correctly.
- Study notes: track the `HP_THREAD_NONE/ACTIVE/PARKED` transitions and how `wait_task_inactive(..., TASK_PARKED)` is used before `create()` callbacks.
