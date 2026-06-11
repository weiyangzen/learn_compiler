# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera.h`
- Purpose: primary shared header for the Prestera switch driver, defining the switch, device, port, event, flooding, router, LAG, and stats data models.
- Important symbols: `struct prestera_switch`, `prestera_port`, `prestera_device`, `prestera_router`, `prestera_lag`, event enums/structs, and MMIO helpers `prestera_write()/prestera_read()`.
- Dependencies: kernel netdev/workqueue/phylink/devlink infrastructure; many forward declarations reveal subsystem boundaries.
- Integration role: this is the central type contract across the Prestera codebase; ACL/counter code stores pointers into `prestera_switch` and `prestera_port`.
- Risks: very broad header surface increases coupling; state fields are protected by a mix of spinlocks, rwlocks, delayed work, and subsystem-specific rules.
- Study notes: treat `prestera_device` as the FW transport abstraction and `prestera_switch` as the in-kernel orchestration object.
