# Research: sources/bpf-next/kernel/time/tick-broadcast.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-broadcast.c`
- Purpose: manages broadcast tick delivery for CPUs whose local clockevent stops in idle or is otherwise unusable, in both periodic and oneshot modes.
- Important symbols/config: global broadcast device/masks, `tick_install_broadcast_device()`, `tick_device_uses_broadcast()`, `tick_broadcast_control()`, periodic handler `tick_handle_periodic_broadcast()`, oneshot machinery under `CONFIG_TICK_ONESHOT` including `tick_handle_oneshot_broadcast()`, `__tick_broadcast_oneshot_control()`, `tick_broadcast_switch_to_oneshot()`.
- Dependencies: clockevent core, cpumask operations, per-CPU `tick_cpu_device`, optional per-CPU oneshot wakeup devices, SMP/IRQ affinity, hrtimer broadcast backend.
- Integration role: mediates between local tick devices and a shared broadcast source; essential for deep idle, C3STOP hardware, and NOHZ oneshot operation.
- Risks: highly stateful mask manipulation (`tick_broadcast_mask`, `_oneshot_mask`, `_pending_mask`, `_force_mask`) and lock ordering around `tick_broadcast_lock`; hrtimer-based broadcast introduces starvation/ping-pong avoidance logic; hotplug/offline paths must not leave CPUs stranded.
- Study notes: the periodic path is simpler; the oneshot section contains most of the tricky logic and is worth tracing separately.
