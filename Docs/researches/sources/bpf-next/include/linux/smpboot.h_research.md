# Research: sources/bpf-next/include/linux/smpboot.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/smpboot.h`
- **Purpose:** Interface for registering per-CPU hotplug-managed kernel threads.
- **Important symbols/configuration:** `struct smp_hotplug_thread` and `smpboot_register_percpu_thread()/smpboot_unregister_percpu_thread()`. The descriptor includes lifecycle callbacks: `create`, `setup`, `cleanup`, `park`, `unpark`, `thread_should_run`, `thread_fn`, `selfparking`, and `thread_comm`.
- **Dependencies:** Basic kernel types plus `struct task_struct` and per-CPU task storage.
- **Integration role:** Standardizes how subsystems create one kernel thread per CPU that follows CPU online/offline transitions cleanly.
- **Risks:** Callbacks run in different contexts and phases; incorrect assumptions about locking, online state, or whether parking is handled internally (`selfparking`) can break hotplug behavior.
- **Study notes:** The struct comment is the core documentation here. The header is intentionally small because the policy is encoded in callback contracts rather than helper logic.
