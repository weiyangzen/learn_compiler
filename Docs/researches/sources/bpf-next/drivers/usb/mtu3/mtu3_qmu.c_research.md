# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.c`
- Purpose: MediaTek SSUSB device-side QMU implementation. Manages a ring of GPD descriptors, programs queue start/current addresses, starts/stops TX/RX queues, and handles QMU done/exception interrupts.
- Important symbols:
  - Descriptor bit helpers: `GPD_FLAGS_*`, `GPD_RX_BUF_LEN*`, `GPD_DATA_LEN*`, `GPD_EXT_*`.
  - Ring helpers: `gpd_dma_to_virt()`, `gpd_virt_to_dma()`, `gpd_ring_init()`, `advance_enq_gpd()`, `advance_deq_gpd()`, `gpd_ring_empty()`.
  - Queue lifecycle: `mtu3_gpd_ring_alloc/free()`, `mtu3_prepare_transfer()`, `mtu3_insert_gpd()`, `mtu3_qmu_start/stop/resume/flush()`.
  - ISR path: `qmu_done_tx/rx()`, `qmu_exception_isr()`, `mtu3_qmu_isr()`.
- Dependencies/integration:
  - Uses DMA pools (`dma_pool_zalloc/free`) and MMIO helpers from `mtu3.h`.
  - Uses `mtu->gen2cp` to select alternate descriptor field layouts.
  - Completes gadget requests via `next_request()` and `mtu3_req_complete()`.
  - Emits tracepoints from `mtu3_trace.h`.
- Risks:
  - `qmu_done_tx/rx()` trust the request queue and GPD ring to stay aligned; mismatch only logs and breaks processing.
  - `gpd_dma_to_virt()` can return `NULL`; some callers do not check before dereferencing.
  - ZLP handling is hardware-generation-specific and intentionally abuses length-error IRQ on old SoCs.
  - Memory ordering is critical: `mb()` before setting `HWO`.
- Study notes:
  - Ring keeps one descriptor reserved to simplify enqueue/full detection.
  - RX errors mark request `-EAGAIN`, set `BPS|HWO`, then resume QMU so completion IRQ can drain it.
  - TX/RX start paths differ materially in ZLP and error-mask programming.
