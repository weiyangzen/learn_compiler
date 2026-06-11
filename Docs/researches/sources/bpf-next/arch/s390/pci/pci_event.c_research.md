# Research: sources/bpf-next/arch/s390/pci/pci_event.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_event.c`
Handles asynchronous PCI error and availability events from the platform and translates them into Linux PCI recovery/removal actions. Important flows are error recovery in `zpci_event_attempt_error_recovery()`, driver callback sequencing (`error_detected`, `mmio_enabled`, `slot_reset`, `resume`), stale-handle filtering in `__zpci_event_error()`, and availability-state transitions in `__zpci_event_availability()`; dependencies include CLP refresh/state queries, PCI error-recovery APIs, bus remove helpers, and status reporting. Integration role is event-driven lifecycle/error coordination between firmware, PCI core, and drivers; risks are state-machine races, stale event ordering, pass-through device exceptions, and permanent-failure escalation. Study note: map PEC codes to behavior before reasoning about recovery.
