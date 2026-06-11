# Research: sources/bpf-next/include/linux/mhi_ep.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mhi_ep.h`
Purpose: endpoint-side counterpart to `mhi.h`, exposing the MHI endpoint controller/device/driver API.

Important symbols/configuration:
- `MHI_EP_DEFAULT_MTU` gives a default receive sizing hint.
- `struct mhi_ep_channel_config` and `struct mhi_ep_cntrl_config` define endpoint channel/controller setup.
- `struct mhi_ep_buf_info` describes host/endpoint transfer buffers plus async completion callback hooks.
- `struct mhi_ep_cntrl` is the endpoint controller state: MMIO, cached host contexts, doorbell info, locks, workqueues, slab caches, transport callbacks, and state fields.
- `struct mhi_ep_device` and `struct mhi_ep_driver` mirror the host-side bus model.

Dependencies: includes `linux/mhi.h`, so endpoint code reuses shared MHI enums and result structures. Also depends on DMA direction and skbuff.

Integration role:
- Registration: `mhi_ep_register_controller`, `mhi_ep_unregister_controller`, `__mhi_ep_driver_register`.
- Lifecycle: `mhi_ep_power_up`, `mhi_ep_power_down`.
- Data path: `mhi_ep_queue_is_empty`, `mhi_ep_queue_skb`.
- Transport abstraction: controller-provided `raise_irq`, mapping, sync/async read/write callbacks bridge endpoint core to actual bus hardware.

Risks:
- Host context caches (`ch_ctx_cache`, `ev_ctx_cache`, `cmd_ctx_cache`) and corresponding host physical addresses imply tight coupling to MHI layout correctness.
- Async callbacks in `mhi_ep_buf_info` mean completion ordering and buffer lifetime are critical.
- Fixed `chdb[4]` suggests an assumption about doorbell interrupt slots that callers must honor.

Study notes: compared with `mhi.h`, this header shows how the endpoint stack needs explicit host-memory read/write primitives instead of direct local ownership of the rings.
