# Research: sources/bpf-next/drivers/bus/mhi/host/internal.h

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/internal.h`
- Purpose: private contract for the MHI host implementation, defining internal state machines, ring/channel/event structures, power-management predicates, helper prototypes, and string-list macros used by tracing and diagnostics.
- Important symbols: `struct mhi_ctxt` owns DMA-visible channel/event/command context tables; `struct mhi_ring` abstracts host-local ring memory plus device doorbell/context pointers; `struct mhi_event` and `struct mhi_chan` carry processing callbacks, locks, DB policy, execution-environment masks, and client bindings.
- State/configuration model: `enum mhi_pm_state`, `enum dev_st_transition`, and `enum mhi_ch_state_type` encode the host PM state machine and deferred transition worker protocol; macros such as `MHI_REG_ACCESS_VALID`, `MHI_DB_ACCESS_VALID`, `MHI_PM_IN_ERROR_STATE`, and `MHI_WAKE_DB_*` centralize policy decisions that the rest of the implementation uses heavily.
- Dependencies: includes `../common.h` for public MHI ABI constants and packet helpers; exposes prototypes implemented across `init.c`, `main.c`, `pm.c`, and firmware/debugfs files not shown.
- Integration role: this header is the glue between all MHI host translation units. It keeps transport drivers generic by defining the callback surface expected in `struct mhi_controller` and by hiding the host runtime’s internal queue/ring/PM details.
- Risks: many invariants are macro-driven rather than type-enforced, so misuse of bitmask PM states versus enum-like indices is easy; `to_mhi_pm_state_str()` and trace code depend on the one-bit encoding convention remaining stable.
- Study notes: understand the dual meaning of PM states as bit values, not simple ordinals, and the difference between offload channels/events and framework-managed ones before reading the queueing/event code.
