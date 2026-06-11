# Research: sources/bpf-next/include/linux/framer/framer.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/framer/framer.h`
- Purpose: generic framer consumer/runtime API for telecom line interfaces like E1/T1.
- Important symbols:
  - Enums `framer_iface`, `framer_clock_type`, `framer_event`.
  - Data structs `framer_config`, `framer_status`.
  - Runtime `struct framer` with device, ops, mutex, refcount-like init/power counters, regulator, notifier and polling work.
  - Consumer APIs for runtime PM, init/power lifecycle, config/status access, notifier registration, and device lookup/devm lookup under `CONFIG_GENERIC_FRAMER`; stubs otherwise.
- Dependencies: err/mutex/notifier/OF/device/workqueue infrastructure.
- Integration role: shared abstraction for framer consumers, hiding provider-specific control details behind uniform config/status/notification methods.
- Risks: lifecycle is reference-counted by counts in the struct, so mismatched init/power calls can leak state. Disabled-config “optional get” returns `NULL` while normal get returns `ERR_PTR`, so caller conventions matter.
- Study notes: notifier and polling fields show the subsystem supports both interrupt-driven and polled link-state change delivery.
