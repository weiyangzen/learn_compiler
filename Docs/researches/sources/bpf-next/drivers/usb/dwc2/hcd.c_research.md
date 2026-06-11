# Research: sources/bpf-next/drivers/usb/dwc2/hcd.c

Source group: `group-003408-7dc21814afa3`
Grouped report: `Docs/researches/groups/group-003408-7dc21814afa3_research.md`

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
