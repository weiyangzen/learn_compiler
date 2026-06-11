# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/dev.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/dev.h`
- Purpose: defines `struct lbs_private`, the main per-device state container, plus a few small support structs.
- Important symbols: `struct lbs_private`, `struct sleep_params`, `struct lbs_mesh_stats`, inline `lbs_iface_active`.
- Dependencies: `defs.h`, `decl.h`, `host.h`, `kfifo`.
- Integration role: central state shared across cfg80211, command, debugfs, firmware, TX/RX, power management, and transport layers.
- Risks: very stateful object with many concurrency domains: waitqueues, timers, kfifo, workqueues, command queues, firmware-loading state, and transport callbacks. Correct lifetime/locking is critical.
- Study notes: visible fields show the architecture clearly: cfg80211 state, command engine, TX path, scan state, WoL/deep sleep, and firmware load machinery all live here.
