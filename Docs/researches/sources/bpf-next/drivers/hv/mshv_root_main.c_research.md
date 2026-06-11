# Research: sources/bpf-next/drivers/hv/mshv_root_main.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_root_main.c`
Purpose: main `mshv_root` module implementation exposing `/dev/mshv`, partition and VP file descriptors, userspace ioctls, memory mapping, scheduling/dispatch logic, and module init/exit.

Important symbols/configuration: registers `miscdevice mshv_dev` named `"mshv"`; only a curated set of passthrough hypercalls is allowed, with a stricter subset when targeting `HV_PARTITION_ID_SELF`. Partitions are created from ioctl flags translated to Hyper-V creation/isolation properties; VPs are created with mapped intercept/register/GHCB pages and stats pages. Memory regions are classified as MMIO, pinned, or movable; movable mappings start as `HV_MAP_GPA_NO_ACCESS` and are populated on GPA intercept. Two execution paths exist for `MSHV_RUN_VP`: hypervisor scheduler (`mshv_run_vp_with_hyp_scheduler()`) and root scheduler (`mshv_run_vp_with_root_scheduler()` / `HVCALL_DISPATCH_VP`), both coordinating explicit/intercept suspend state. Module init validates environment, initializes SynIC, VMM caps, scheduler type, debugfs, irqfd cleanup WQ, and installs `mshv_isr`.

Dependencies/integration: this is the integration hub for nearly every other file: eventfd, IRQ routing, regions, debugfs, SynIC, hypercall wrappers, stats, and tracepoints. It also consumes Linux anon inode, mmap, cpuhotplug, notifier, and Hyper-V core helpers.

Risks: lifetime and teardown are intricate. `destroy_partition()` depends on refcount reaching zero and conditionally drains VP signals before removal. A visible cleanup bug exists in `mshv_partition_ioctl_initialize()`: on debugfs creation failure it calls `hv_call_finalize_partition()` then `hv_call_withdraw_memory()`, but the label name `finalize_partition` suggests confusion and there is no rollback of any later partially created state beyond those calls. More serious, `mshv_ioctl_passthru_hvcall()` allows only hypercalls whose input begins with a `u64 partition_id`; that assumption is critical and manually curated. Scheduling paths are race-prone by nature, especially around suspend, signal draining, and root-scheduler blocked/dispatched flags.

Study notes: this file is best read in slices: device/ioctl plumbing, partition lifecycle, VP run loop, memory-region handling, and module initialization. The root-scheduler path depends heavily on stats-page counter `HV_VP_COUNTER_ROOT_DISPATCH_THREAD_BLOCKED`.
