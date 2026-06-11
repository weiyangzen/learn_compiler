## `sources/bpf-next/drivers/usb/dwc2/hcd.c`

Purpose: main DWC2 host-controller implementation for Linux `hc_driver`. It owns host-mode core bring-up, channel programming, URB/QH/QTD lifecycle, hub emulation for the single root port, power-management transitions, and glue to USB core callbacks.

Important symbols/configuration:
- Core/mode init: `dwc2_core_init()`, `dwc2_core_host_init()`, `dwc2_hcd_reinit()`, `_dwc2_hcd_start()`, `_dwc2_hcd_stop()`.
- Interrupt masks and register setup: `dwc2_enable_common_interrupts()`, `dwc2_enable_host_interrupts()`, `dwc2_disable_host_interrupts()`, `dwc2_gahbcfg_init()`, `dwc2_gusbcfg_init()`, `dwc2_config_fifos()`, `dwc2_calc_frame_interval()`.
- Host-channel execution: `dwc2_hc_init()`, `dwc2_hc_start_transfer()`, `dwc2_hc_continue_transfer()`, `dwc2_hc_halt()`, `dwc2_hc_cleanup()`, `dwc2_hc_start_transfer_ddma()`.
- Scheduler entry points: `dwc2_assign_and_init_hc()`, `dwc2_hcd_select_transactions()`, `dwc2_hcd_queue_transactions()`, `dwc2_process_periodic_channels()`, `dwc2_process_non_periodic_channels()`.
- USB core interface: `_dwc2_hcd_urb_enqueue()`, `_dwc2_hcd_urb_dequeue()`, `_dwc2_hcd_endpoint_disable()`, `_dwc2_hcd_hub_control()`, `_dwc2_hcd_suspend()`, `_dwc2_hcd_resume()`, `dwc2_hc_driver`.
- Power states and OTG role-switch: `dwc2_conn_id_status_change()`, `dwc2_port_suspend()`, `dwc2_port_resume()`, host partial-power-down / hibernation / clock-gating helpers.
- Config-sensitive behavior is heavily driven by `hsotg->params`: `host_dma`, `dma_desc_enable`, `dma_desc_fs_enable`, `enable_dynamic_fifo`, `uframe_sched`, `change_speed_quirk`, `power_down`, `reload_ctl`, `no_clock_gating`, `en_multiple_tx_fifo`, `lpm`, `phy_ulpi_ext_vbus`, `ts_dline`.

Dependencies:
- Direct hardware register access via `dwc2_readl()`/`dwc2_writel()` and many register bit macros from `core.h`.
- Queue-head/transfer scheduling helpers declared in `hcd.h` and implemented elsewhere (`dwc2_hcd_qh_*`, `dwc2_hcd_qtd_*`, `dwc2_hcd_start_xfer_ddma()`).
- Linux USB HCD APIs: `usb_create_hcd`, `usb_add_hcd`, `usb_hcd_link_urb_to_ep`, `usb_hcd_giveback_urb`, root-hub helpers, bandwidth accounting, DMA mapping.
- Regulator/PHY/workqueue/timer subsystems for VBUS control, PHY suspend/reset, delayed start/reset, wakeup handling.

Integration role:
- Central coordination layer between Linux USB core and DWC2 hardware.
- Maintains software scheduling state in `hsotg` lists (`non_periodic_sched_*`, `periodic_sched_*`, `free_hc_list`) and converts queued URBs into programmed host channels.
- Provides the root-hub view and port feature/state handling expected by USB hub class requests.
- Chooses between slave FIFO mode, buffer DMA, and descriptor DMA flows.

Risks:
- Several paths depend on strict lock/IRQ context requirements; many functions document “must be called with interrupt disabled and spinlock held”. Violations would be high-risk race bugs.
- Alignment handling is subtle: `dwc2_read_packet()` explicitly notes unaligned destination is TODO; split IN DMA uses temporary aligned buffers; general URB DMA path may allocate shadow buffers.
- Multiple power-state paths (`partial power down`, `hibernation`, `clock gating`) restore registers and PHY state differently; easy area for resume regressions.
- FIFO sizing can still be invalid after fallback calculation; code only logs `invalid fifo sizes`.
- Descriptor-DMA enablement is opportunistic and can be toggled off at runtime based on hardware revision/mode checks.
- Role-switch and disconnect/reconnect handling includes race mitigation via extra `HPRT0` re-checks, implying known timing sensitivity.

Study notes:
- Read this together with `hcd.h` for data structures and with `hcd_ddma.c` for descriptor-DMA completion/setup.
- The control flow is easiest to follow in layers: USB core callback -> QH/QTD creation -> channel assignment -> transfer start -> interrupt/completion -> requeue/release.
- The periodic vs non-periodic schedulers are separate and use different FIFO/resource constraints.
- `dwc2_hcd_hub_control()` is the authoritative root-port behavior map for suspend/reset/power/change bits.

## `sources/bpf-next/drivers/usb/dwc2/hcd.h`

Purpose: host-mode public/private header defining the core software objects (`dwc2_host_chan`, `dwc2_qh`, `dwc2_qtd`, `dwc2_hcd_urb`, `dwc2_tt`), scheduling enums/helpers, and HCD/DDMA function prototypes.

Important symbols/configuration:
- Transfer/state objects:
  - `struct dwc2_host_chan`: per-hardware-channel execution state, including DMA addresses, split fields, PID, halt flags, descriptor-DMA metadata.
  - `struct dwc2_qh`: per-endpoint scheduling state, including bandwidth/schedule info, TT state, descriptor list pointers, timers.
  - `struct dwc2_qtd`: per-URB execution state, including control phase, split/isoc progress, error counters.
  - `struct dwc2_hcd_urb`: internal URB wrapper used instead of Linux `struct urb` in lower layers.
  - `struct dwc2_tt`: DWC2-owned data hung from `usb_tt->hcpriv`, mainly low-speed periodic bitmaps and refcounting.
- Enums/macros:
  - `enum dwc2_control_phase`, `enum dwc2_transaction_type`.
  - PID aliases `DWC2_HC_PID_*`.
  - Split position aliases `DWC2_HCSPLT_XACTPOS_*`.
  - `dwc2_qh_is_non_per()`, `URB_GIVEBACK_ASAP`, `URB_SEND_ZERO_PACKET`.
- Inline helpers:
  - Pipe inspection (`dwc2_hcd_get_ep_num`, `_is_pipe_*`, `_get_maxp*`, `_get_dev_addr`).
  - Frame arithmetic (`dwc2_frame_num_gt/le/inc/dec`, `dwc2_full_frame_num`, `dwc2_micro_frame_num`).
  - Register helpers (`dwc2_hsotg_to_hcd()`, `disable_hc_int()`, `dwc2_read_hprt0()`, `dwc2_read_core_intr()`).
  - URB wrapper accessors for status, length, isoc descs, bandwidth allocation checks.

Dependencies:
- Relies on USB core types/macros (`USB_ENDPOINT_XFER_*`, `USB_DIR_IN`, `usb_tt`, `usb_host_endpoint`, `urb`).
- Assumes register and bitfield definitions from `core.h`/other DWC2 headers (`TSIZ_*`, `HCSPLT_*`, `HFNUM_MAX_FRNUM`, `FRLISTEN_64_SIZE`).
- Declares interfaces implemented across `hcd.c`, `hcd_ddma.c`, and `hcd_queue.c`.

Integration role:
- Shared contract across all host-side DWC2 implementation files.
- Encodes how scheduler state, DMA descriptors, split transactions, and bandwidth metadata are carried between enqueue, execution, and completion paths.

Risks:
- Many bitfields are tightly packed and hardware-shaped; changing sizes/order would be ABI-like breakage inside the driver.
- `dwc2_hcd_qtd_unlink_and_free()` only deletes list linkage and frees memory; callers must ensure completion/cleanup already happened.
- `dwc2_read_hprt0()` intentionally masks write-clear bits; bypassing it when modifying `HPRT0` can cause accidental status clears.
- Frame comparison helpers depend on modulo arithmetic assumptions; misuse can create subtle schedule rollover bugs.

Study notes:
- This header is the quickest way to understand the driver’s state model.
- `dwc2_qh` contains both USB scheduling semantics and DDMA-only fields; not every field is active in every mode.
- The comments are unusually detailed and are worth treating as the primary design notes for host scheduling behavior.

## `sources/bpf-next/drivers/usb/dwc2/hcd_ddma.c`

Purpose: descriptor-DMA-specific host implementation. It allocates/programs DMA descriptor rings and frame lists, starts DDMA transfers, and completes them by walking descriptor status instead of FIFO/request-queue logic.

Important symbols/configuration:
- Descriptor/frame-list utilities: `dwc2_frame_list_idx()`, `dwc2_desclist_idx_inc/dec()`, `dwc2_max_desc_num()`, `dwc2_frame_incr_val()`.
- Memory management: `dwc2_desc_list_alloc/free()`, `dwc2_frame_list_alloc/free()`, `dwc2_hcd_qh_init_ddma()`, `dwc2_hcd_qh_free_ddma()`.
- Periodic scheduling hardware enablement: `dwc2_per_sched_enable()`, `dwc2_per_sched_disable()`, `dwc2_update_frame_list()`.
- Transfer startup: `dwc2_init_non_isoc_dma_desc()`, `dwc2_init_isoc_dma_desc()`, `dwc2_hcd_start_xfer_ddma()`.
- Completion: `dwc2_complete_non_isoc_xfer_ddma()`, `dwc2_complete_isoc_xfer_ddma()`, `dwc2_hcd_complete_xfer_ddma()`.
- Descriptor programming details:
  - Non-isochronous descriptors use `HOST_DMA_NBYTES_*`, `HOST_DMA_SUP`, `HOST_DMA_IOC`, `HOST_DMA_EOL`, `HOST_DMA_A`.
  - Isochronous descriptors use frame-based indexing, `HOST_DMA_ISOC_NBYTES_*`, and special IOC placement logic.
- Constants shaping behavior: `MAX_DMA_DESC_NUM_GENERIC`, `MAX_DMA_DESC_NUM_HS_ISOC`, `MAX_ISOC_XFER_SIZE_FS`, `MAX_ISOC_XFER_SIZE_HS`, `DESCNUM_THRESHOLD`.

Dependencies:
- Uses `struct dwc2_qh`, `dwc2_host_chan`, `dwc2_qtd`, and DDMA hooks declared in `hcd.h`.
- Depends on DWC2 register access and host-channel start/halt helpers from `hcd.c`/`core.h`.
- Uses Linux DMA APIs for mapping/syncing descriptor memory and frame lists.

Integration role:
- Activated when `hsotg->params.dma_desc_enable` is true.
- Replaces the slave/buffer-DMA packet queueing path with descriptor-ring programming, especially for high-throughput and periodic endpoints.
- Maintains `HFLBADDR` frame-list state for periodic DDMA scheduling and cooperates with the generic scheduler by releasing/reassigning channels and re-adding QHs.

Risks:
- Explicitly rejects split transfers in DDMA mode (`dwc2_hcd_qh_init_ddma()` returns `-EINVAL`), so scheduling logic must keep split-capable endpoints out of this mode.
- DMA sync directions look asymmetric in a few alloc/free paths (`DMA_TO_DEVICE` mapping paired with `DMA_FROM_DEVICE` unmap), which is worth extra scrutiny when auditing correctness.
- Isochronous logic is frame-rollover sensitive and uses nontrivial “skip frame” heuristics to avoid racing hardware fetch of the wrong descriptor.
- `dwc2_release_channel_ddma()` includes defensive logic for double cleanup, implying known disconnect/endpoint-disable edge cases.
- Completion semantics differ by transfer type; isochronous completion largely relies on per-packet status, while non-isoc completion updates wrapped URB state incrementally.

Study notes:
- Read this after `dwc2_assign_and_init_hc()` / `dwc2_hc_start_transfer_ddma()` in `hcd.c`; that gives the generic-to-DDMA handoff.
- The two mental models are:
  - Non-isoc DDMA: linear descriptor list over one or more QTDs.
  - Isoc DDMA: circular frame-indexed descriptor schedule tied to `FrameList`.
- IOC placement policy is central to how often software re-enters completion scanning, especially for isochronous streams.
