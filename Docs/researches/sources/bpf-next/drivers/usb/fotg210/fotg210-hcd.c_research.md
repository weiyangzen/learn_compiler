# Research: sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.c

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.c`

- Purpose: full host-side FOTG210 HCD, modeled closely on Linux EHCI. It owns controller bring-up/shutdown, root-hub emulation, async/periodic/iso scheduling, IRQ handling, debugfs/sysfs exposure, DMA pool management, and USB core `hc_driver` registration.
- Important symbols/configuration:
  - Module params `log2_irq_thresh`, `park`, `hird` tune IRQ latency, async parking, and LPM resume duration.
  - Scheduler knobs `FOTG210_TUNE_*` and `FOTG210_TUNE_FLS` shape retry count, NAK throttle, mult, and frame-list length.
  - Debug helpers `dbg_*`, debugfs files `async` / `periodic` / `registers`, and sysfs attribute `uframe_periodic_max`.
  - Timer machinery is centralized in `event_delays_ns[]`, `event_handlers[]`, `fotg210_enable_event()`, and `fotg210_hrtimer_func()`.
- Dependencies/integration:
  - Consumes hardware layout and queue descriptor definitions from [`fotg210-hcd.h`](sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.h).
  - Uses common device wrapper from [`fotg210.h`](sources/bpf-next/drivers/usb/fotg210/fotg210.h), Linux USB HCD APIs, DMA pools/coherent memory, debugfs, sysfs, and OTG registers.
  - Probe path is `fotg210_hcd_probe()` -> `fotg210_setup()` -> `fotg210_init()` -> `usb_add_hcd()`.
- Risks:
  - Very stateful lock/timer/unlink logic: `qh_state`, `async_unlink*`, `intr_unlink*`, `scanning/need_rescan`, and giveback lock drops are easy places for race regressions.
  - `event_delays_ns[]` and `event_handlers[]` must stay in enum order from the header.
  - Endpoint/port handling assumes a single root-port register path in practice; hub code is not obviously generalized beyond the visible `port_status` register.
  - Short-read, TT-buffer-clear, and retry behavior intentionally encode silicon/workaround assumptions; changing them affects correctness more than performance.
- Study notes:
  - Main data-flow entry points are `fotg210_urb_enqueue()` / `fotg210_urb_dequeue()`.
  - Async path centers on `qh_urb_transaction()`, `submit_async()`, `scan_async()`, `end_unlink_async()`.
  - Periodic interrupt path centers on `qh_schedule()`, `intr_submit()`, `scan_intr()`.
  - Isochronous path uses `fotg210_iso_stream`, `itd_*()` helpers, and `scan_isoc()`.
  - Root-hub behavior lives in `fotg210_hub_status_data()` and `fotg210_hub_control()`.
