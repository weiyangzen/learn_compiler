# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.h`
- Purpose: public interface and state container for the shared-memory IPC layer.
- Important symbols: callback structs `qtnf_shm_ipc_int` and `qtnf_shm_ipc_rx_callback`, direction enum, `struct qtnf_shm_ipc`, and `qtnf_shm_ipc_irq_handler()` inline wrapper.
- Dependencies: workqueues, completions, and region definitions from `shm_ipc_defs.h`.
- Integration role: packages transport state so bus code can embed one object per inbound/outbound region and dispatch interrupts generically.
- Risks: `waiting_for_ack` is only a `u8`; concurrency safety relies on `READ_ONCE/WRITE_ONCE` and protocol discipline rather than a heavier lock. `qtnf_shm_ipc_free` only completes waiters; it does not flush queued work.
- Study notes: outbound and inbound directions share one struct, with behavior selected by `irq_handler` during init.
