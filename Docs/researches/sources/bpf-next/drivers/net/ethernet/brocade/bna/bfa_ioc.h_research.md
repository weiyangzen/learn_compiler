# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc.h`
- Purpose: internal/public interface for the IOC subsystem, including hardware register mapping, mailbox abstractions, callback hooks, IOC state objects, hardware backend vtable, and flash helper APIs.
- Key symbols/config: `struct bfa_pcidev`, `struct bfa_dma`, `struct bfa_ioc_regs`, `struct bfa_mbox_cmd`, `struct bfa_ioc_mbox_mod`, `struct bfa_ioc_cbfn`, `struct bfa_ioc_notify`, `struct bfa_iocpf`, `struct bfa_ioc`, `struct bfa_ioc_hwif`, and `struct bfa_flash`; DMA address helpers `bfa_dma_be_addr_set` and `bfa_alen_set`.
- Dependencies/integration: includes `bfa_cs.h`, `bfi.h`, and `cna.h`; provides the shared contract consumed by `bfa_ioc.c`, higher-level modules like CEE/flash, and ASIC-specific IOC backends.
- Risks/study notes: many fields are exposed rather than encapsulated, so callers can easily depend on internals; `bfa_nw_ioc_mbox_queue()` explicitly assumes caller-side serialization; `bfa_ioc_notify_init` only fills callback fields and does not initialize list links; this header is the best map of who owns what in IOC state before diving into the implementation.
