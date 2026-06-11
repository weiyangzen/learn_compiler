# Research: sources/bpf-next/drivers/usb/host/ehci-hcd.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-hcd.c`
- Purpose: shared EHCI host-controller core implementing controller init/reset/run/stop/shutdown, IRQ handling, URB scheduling entry points, endpoint teardown/reset, PM helpers, debug/sysfs setup, and driver-template cloning for platform-specific overrides.
- Important symbols/config: tuning module params (`log2_irq_thresh`, `park`, `ignore_oc`), exported helpers `ehci_handshake()`, `ehci_reset()`, `ehci_setup()`, `ehci_suspend()`, `ehci_resume()`, the generic `ehci_hc_driver`, and `ehci_init_driver()` for platform wrappers.
- Dependencies/integration: includes subordinate implementation files (`ehci-dbg.c`, `ehci-hub.c`, `ehci-mem.c`, `ehci-q.c`, `ehci-sched.c`, `ehci-sysfs.c`, `ehci-timer.c`); platform drivers in this subset either use this generic driver table or override small pieces of it.
- Risks: highly concurrent core with lock-sensitive IRQ, timer, and completion paths; power-loss vs preserved-power resume is bifurcated; several behaviors depend on controller quirks and subordinate files not shown here.
- Study notes: the architectural spine is `ehci_setup()` -> `ehci_init()` -> `ehci_run()` for bring-up, `ehci_irq()` for event dispatch, and `ehci_urb_enqueue()` / `ehci_urb_dequeue()` for transfer entry points.
