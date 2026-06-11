# Research: sources/bpf-next/drivers/scsi/bfa/bfa.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa.h`
- Purpose: primary HAL-facing header for the BFA Fibre Channel adapter core. It defines request/response queue helpers, interrupt and MSI-X abstractions, IOCFC state/events, FAA request state, callback queue helpers, and the public attach/init/ISR/control API surface.
- Important symbols/config: `bfa_reqq_*` / `bfa_rspq_*` macros implement circular queue access over DMA-backed rings and MMIO doorbells; `BFA_REQQ_*` queue IDs collapse most control traffic onto queue `0` and reserve `1..3` for QoS IO; `struct bfa_hwif_s` is the chip-family vtable; `struct bfa_iocfc_s` is the central runtime object for queue pointers, DMA blocks, config buffers, callback bookkeeping, and hardware hooks.
- Dependencies: pulls in driver types and Linux-facing scaffolding from `bfad_drv.h`, common services/macros from `bfa_cs.h`, public service/config schemas from `bfa_defs_svc.h`, firmware interface message types from `bfi.h`, and IOC services from `bfa_ioc.h`.
- Integration role: every core/module implementation in this subset hangs off these definitions; the queue macros and register tables are the ABI boundary between host driver code and firmware/hardware queue layout.
- Risks: ring math assumes queue sizes are power-of-two because indices are wrapped with `& (size - 1)`; macros dereference DMA shadow pointers as raw `u32 *`; many helpers are macros with side effects; callback queue semantics (`once`, `pre_rmv`, status-vs-normal callback fields) are subtle and easy to misuse.
- Study notes: trace `struct bfa_iocfc_s` first, then the queue macros, then the public functions (`bfa_iocfc_attach/init/start/stop`, interrupt helpers, `bfa_attach`) to understand control flow.
