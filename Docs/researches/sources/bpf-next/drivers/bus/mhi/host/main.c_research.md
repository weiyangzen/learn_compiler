# Research: sources/bpf-next/drivers/bus/mhi/host/main.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/main.c`
- Purpose: core runtime datapath for MHI host operation: register access wrappers, doorbell writes, ring arithmetic, event processing, channel command sequencing, buffer queueing, and MHI child-device creation/destruction.
- Important symbols: `mhi_read_reg*()`/`mhi_write_reg*()` wrap controller-specific MMIO access; `mhi_ring_chan_db()` and peers publish producer indices with ordering barriers; `mhi_process_ctrl_ev_ring()` and `mhi_process_data_event_ring()` decode event TREs and drive state transitions, completions, and callbacks; `mhi_queue()`/`mhi_gen_tre()` build transfer descriptors and coordinate runtime PM/dev-wake.
- Dependencies: consumes nearly every structure/macro in `internal.h`, especially TRE field helpers from `common.h`; calls PM helpers in `pm.c`, tasklets/IRQ handlers set up in `init.c`, and controller-provided DMA mapping strategy via `map_single`/`unmap_single`.
- Integration role: this is the steady-state engine after initialization. Transport drivers only supply MMIO/PM primitives; `main.c` converts those into device-visible rings, client-facing `mhi_queue_*()` APIs, and Linux device/driver binding behavior for MHI channels.
- Risks: ring correctness is subtle. Pointer validation (`is_valid_ring_ptr`) protects against device corruption, but stale or malformed event pointers still only log and continue. Queueing assumes matching `buf_ring`/`tre_ring` movement and correct callback presence from `mhi_probe()`. Runtime PM refs differ for TX vs RX and must stay balanced.
- Study notes: `parse_xfer_event()` is the critical completion path; it handles chained TREs, unmapping, callback invocation, and pending-packet accounting. `mhi_update_channel_state()` is the synchronous command/response path for start/stop/reset and is central to transfer lifecycle management.
