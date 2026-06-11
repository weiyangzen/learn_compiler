# Research: sources/bpf-next/drivers/scsi/bfa/bfa_modules.h

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_modules.h`
- Purpose: aggregate module-container definitions for the top-level `struct bfa_s`, plus attach/meminfo/iocdisable entry points for major FC modules.
- Important symbols/configuration: `struct bfa_modules_s` embeds all module instances; `struct bfa_s` is the root driver object and owns `ioc`, `iocfc`, `timer_mod`, completion queues, request-wait queues, MSI-X state, and the module aggregate; `BFA_CACHELINE_SZ` and trace enum constants are shared configuration.
- Dependencies: includes common core/service headers (`bfa_cs.h`, `bfa.h`, `bfa_svc.h`, `bfa_fcpim.h`, `bfa_port.h`) and therefore sits at a high aggregation layer.
- Integration role: this header defines object composition rather than behavior. It ties IOC, port, FCP, FCXP, remote-port, diagnostics, flash, PHY, FRU, and config modules into one driver instance used by attach/init code elsewhere.
- Risks: large embedded-object graph means initialization order matters; almost every module depends on `struct bfa_s` ownership and shared queues/IOC, so partial init or teardown bugs can cascade.
- Study notes: use this file as the map of “what lives inside `struct bfa_s`”; it is useful for locating module ownership and DMA/KVA segment macros declared in other headers.
