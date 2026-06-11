# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.c`
- Purpose: main Cadence gadget-mode implementation for non-EP0 endpoints, request lifecycle, TRB-ring management, interrupt handling, hardware configuration, and silicon workarounds.
- Important symbols:
  - Ring/request helpers: `cdns3_select_ep`, `cdns3_allocate_trb_pool`, `cdns3_ep_inc_enq/deq`, `cdns3_trb_handled`, `cdns3_transfer_completed`.
  - Queueing path: `__cdns3_gadget_ep_queue()`, `cdns3_gadget_ep_queue()`, `cdns3_start_all_request()`, `cdns3_ep_run_transfer()`, `cdns3_ep_run_stream_transfer()`.
  - Completion/unmap path: `cdns3_gadget_giveback()`.
  - Endpoint control: `cdns3_ep_config()`, `cdns3_gadget_ep_enable/disable`, `cdns3_gadget_ep_dequeue`, halt/clear-halt helpers.
  - Device lifecycle: `cdns3_gadget_start/exit`, `cdns3_gadget_udc_start/stop`, IRQ handlers, suspend/resume registration in `cdns3_gadget_init()`.
  - Workarounds:
    - WA1: stale TRB data-address hazard on older controllers.
    - WA2: descriptor-missing / shared FIFO unblock path for older OUT endpoints.
- Dependencies:
  - Depends on `core.h`, `drd.h`, `gadget-export.h`, `cdns3-gadget.h`, trace hooks, DMA APIs, runtime PM, and gadget core.
  - Shares EP0 logic with `cdns3-ep0.c`.
- Integration role:
  - This is the gadget engine behind the platform/core DRD layer.
  - It translates generic `usb_ep_ops`/`usb_gadget_ops` into Cadence register programming and TRB ownership changes.
  - It also registers the device-role driver (`struct cdns_role_driver`) with core DRD code.
- Risks:
  - Very high state complexity: pending vs deferred request lists, stream vs non-stream paths, EP flags, cycle bits, and version-specific branches.
  - WA1/WA2 paths materially alter queueing/completion semantics on pre-V2/V3 hardware.
  - `cdns3_gadget_ep_disable()` polls `ep_cmd` but never stores the poll result into `ret`; timeout reporting looks ineffective.
  - Ring-wrap and link-TRB handling are delicate, especially with `TRBS_PER_SEGMENT == 2`, ISO duplication, and stream endpoints.
  - Many operations rely on endpoint selection caching (`selected_ep`) and holding `priv_dev->lock`.
- Study notes:
  - Read in layers:
    1. Request/list model: deferred vs pending.
    2. TRB ring format and cycle management.
    3. IRQ completion path.
    4. Only then study WA1/WA2.
  - `cdns3_ep_config()` plus `cdns3_gadget_check_config()` explain how on-chip buffer allocation constrains endpoint enablement.
  - Version checks (`DEV_VER_*`) are essential; behavior changes significantly across controller revisions.
