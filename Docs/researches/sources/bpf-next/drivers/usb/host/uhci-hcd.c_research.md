# Research: sources/bpf-next/drivers/usb/host/uhci-hcd.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-hcd.c`
Core UHCI controller implementation: controller reset/configure/start/stop, interrupt handling, frame-number tracking, root-hub suspend/resume orchestration, debugfs setup, DMA pool/frame-list allocation, and module registration of bus glue (`uhci-pci.c`, `uhci-grlib.c`, `uhci-platform.c`) plus included subsystems (`uhci-debug.c`, `uhci-q.c`, `uhci-hub.c`). Important symbols include root-hub state machine helpers (`suspend_rh`, `wakeup_rh`, `start_rh`), generic reset routines for non-PCI hosts, `uhci_irq`, `uhci_start`, `uhci_stop`, and module params `ignore_oc`/`debug`. Integration role is the shared engine all bus variants use; risks are tight dependence on periodic polling for frame tracking/progress, many hardware quirks around suspend/wakeup/halt, and complex lifetime rules split across included source files.
