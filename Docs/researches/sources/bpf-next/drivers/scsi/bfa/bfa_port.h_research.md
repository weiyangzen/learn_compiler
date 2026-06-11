# Research: sources/bpf-next/drivers/scsi/bfa/bfa_port.h

Source group: `group-003186-870ca0b3262b`
Grouped report: `Docs/researches/groups/group-003186-870ca0b3262b_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_port.h`
- Purpose: declares the public port and CEE module interfaces and their per-instance state objects.
- Important symbols/configuration: `struct bfa_port_s` tracks IOC pointer, mailbox commands, pending flags, callbacks, stats DMA buffer, IOC notifier, and policy flags (`pbc_disabled`, `dport_enabled`); `struct bfa_cee_s` parallels that structure for CEE config/stats/reset operations; `BFA_MEM_PORT_DMA()` and `BFA_MEM_CEE_DMA()` expose embedded DMA segment descriptors for higher-level memory setup.
- Dependencies: includes `bfa_defs_svc.h`, `bfa_ioc.h`, and `bfa_cs.h`, so it depends on common status types, IOC transport types, and DMA helpers.
- Integration role: this header is the boundary consumed by attach/init code and by higher-level driver services that request port stats, port enable/disable, or CEE data.
- Risks: state is mostly mutable booleans and callback pointers rather than a stricter state machine; callers must honor single-request-at-a-time semantics implied by `*_pending` flags.
- Study notes: read this header together with `bfa_port.c`; most fields map directly to one mailbox command path, which makes it easy to correlate request state, DMA buffers, and IOC notifications.
