# Research: sources/bpf-next/drivers/misc/tifm_7xx1.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/tifm_7xx1.c`
- Purpose: host controller driver for TI FlashMedia 7xx1 PCI devices, managing sockets, interrupts, media insertion/removal, and suspend/resume handling.
- Important symbols: interrupt bit macros (`TIFM_IRQ_*`), media switch workqueue handler `tifm_7xx1_switch_media()`, power sequencing `tifm_7xx1_toggle_sock_power()`, PCI probe/remove.
- Core flow: PCI probe enables device, allocates a `tifm_adapter`, maps BAR0, requests IRQ, registers adapter with the tifm core, and enables socket-change interrupts. Interrupts dispatch per-socket FIFO/card events and schedule media re-scan work. The work item unregisters dead sockets, power-cycles slots, and allocates/registers new `tifm_dev` instances.
- Dependencies: tifm core APIs (`tifm_alloc_adapter`, `tifm_alloc_device`, `tifm_add_adapter`, workqueue helpers), PCI/MMIO/IRQ APIs.
- Integration role: hardware-facing layer underneath the generic tifm bus/core; it populates `fm->sockets[]` and powers sockets on/off.
- Risks: media-switch logic drops the adapter lock around `device_unregister()` and device registration, so correctness depends on the surrounding state machine. Resume has a completion-based path for “good” sockets and a workqueue path for “bad” sockets; that split is subtle and race-sensitive.
- Study notes: study probe/remove alongside `tifm_core.c`; this file owns hardware power/IRQ behavior, while card driver binding happens through the tifm bus.
