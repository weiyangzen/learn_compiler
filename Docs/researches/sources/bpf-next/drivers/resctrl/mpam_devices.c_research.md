# Research: sources/bpf-next/drivers/resctrl/mpam_devices.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/mpam_devices.c`
- Purpose: core MPAM MSC/RIS discovery, feature probing, configuration programming, monitor reads, IRQ/error handling, CPU hotplug integration, and global enable/disable state machine.
- Important symbols: the hierarchy `mpam_class -> mpam_component -> mpam_vmsc -> mpam_msc_ris` models shared controls across hardware blocks; `mpam_msc` represents one hardware MSC. Key flows are `mpam_msc_hw_probe()`, `mpam_ris_hw_probe()`, `mpam_enable_once()`, `mpam_disable()`, `mpam_apply_config()`, `mpam_msmon_read()`, and hotplug callbacks. Quirk support is explicit for NVIDIA T241 and ARM CMN-650.
- Dependencies/config: ACPI MPAM resource parsing, CPU/cache/NUMA topology helpers, SRCU for mostly-read lists, per-CPU IRQs, `smp_call_on_cpu()` to access MSCs from accessible CPUs, and optional resctrl handoff via `mpam_resctrl_*()`.
- Integration role: this file is the authoritative MPAM runtime. Firmware/ACPI creates MSC platform devices; this driver probes them, discovers register capabilities, merges them into cross-system abstractions, allocates per-PARTID config arrays, and enables resctrl only after all reachable MSCs are probed and IRQ-safe.
- Risks/study notes: concurrency is the hard part. The code combines SRCU, multiple mutexes, raw spinlocks, CPU hotplug, workqueues, and remote CPU calls. Error IRQs are treated as software bugs and trigger full teardown. Feature-merging rules distinguish aliasing resources from truly separate ones; understanding `__props_mismatch()` is key to understanding what resctrl can safely expose. There are a few suspicious details worth reading closely, especially config write/reset paths and monitor NRDY/overflow handling.
