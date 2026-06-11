# Research: sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_core.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug_core.c`
- Purpose: generic CompactPCI hotplug state machine, slot registry, interrupt/polling worker threads, and `hotplug_slot_ops`.
- Important symbols: global slot list under `list_rwsem`; `controller`; worker threads `event_thread()` / `poll_thread()`; slot ops for power/attention/latch/adapter status; controller registration/start/stop exports.
- Integration role: owns user-visible slot objects, reacts to ENUM events, translates PICMG INS/EXT state into PCI configure/unconfigure actions through `cpci_configure_slot()` / `cpci_unconfigure_slot()`.
- Dependencies: controller ops from board drivers, helper functions from `cpci_hotplug_pci.c`, kernel threads, IRQ subsystem, and `pci_hotplug`.
- Risks: `enable_slot()` stub currently returns 0 and does not actually configure, so operational insertion is driven by event processing rather than direct sysfs enable requests. Thread shutdown and `thread_finished` handling are simple and assume orderly controller lifecycle.
- Study notes: event semantics live in `check_slots()`. That function explains how INS, EXT, and “improperly removed” states are interpreted.
