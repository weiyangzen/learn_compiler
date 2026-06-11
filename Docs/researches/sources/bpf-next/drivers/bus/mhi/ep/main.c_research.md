# Research: sources/bpf-next/drivers/bus/mhi/ep/main.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/main.c`
- Purpose: main MHI endpoint bus implementation. It registers controllers and client drivers, drives host-facing state transitions, processes command/channel rings, creates per-channel MHI devices, and handles IRQ/workqueue orchestration.
- Important symbols: `mhi_ep_register_controller()/unregister_controller()`, `mhi_ep_power_up()/power_down()`, `mhi_ep_irq()`, `mhi_ep_send_event()` and completion helpers, `mhi_ep_process_cmd_ring()`, `mhi_ep_create_device()`, exported queue helpers like `mhi_ep_queue_skb()`.
- Dependencies/integration: uses MMIO/ring/state helpers from sibling files, Linux bus/device APIs, async read/write callbacks supplied by the transport controller, and the shared MHI protocol macros.
- Risks/study notes: channel pairing is hardcoded as UL even / DL odd, and device creation assumes adjacent channels share a name. There is heavy workqueue-based concurrency with `state_lock`, `event_lock`, per-channel locks, and a list spinlock; understanding which path owns `ring->rd_offset` vs `mhi_chan->rd_offset` is important. Error handling often degrades to SYS_ERR and host reset recovery rather than local repair.
