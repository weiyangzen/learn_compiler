# Research: sources/bpf-next/drivers/usb/host/ohci-hcd.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-hcd.c`
- Core OHCI host-controller implementation: initializes controller state, starts/stops hardware, handles IRQs, enqueues/dequeues URBs, manages shutdown/restart/suspend/resume, and publishes the generic `hc_driver` template used by bus-glue drivers.
- Important symbols/config: `number_of_tds()`, `ohci_urb_enqueue()/dequeue()`, `ohci_init()`, `ohci_run()`, `ohci_irq()`, `io_watchdog_func()`, `ohci_stop()`, `ohci_restart()`, `ohci_suspend()/resume()`, `ohci_init_driver()`; module params `distrust_firmware` and `no_handshake`; timing constants `STATECHANGE_DELAY`, `IO_WATCHDOG_DELAY`; conditional `IR_DISABLE`, `IRQ_NOTMINE`, many `CONFIG_*` gated subdrivers.
- Dependencies/integration: pulls in `ohci.h`, `pci-quirks.h`, and directly includes `ohci-hub.c`, `ohci-dbg.c`, `ohci-mem.c`, `ohci-q.c`, so this file is the compilation hub for core scheduling, memory, root-hub, and debug logic. Risks/study notes: heavy lock/IRQ ordering, mixed shutdown/error paths, hardware-quirk branches, and watchdog-based recovery for missing done-queue updates are the main correctness hotspots.
