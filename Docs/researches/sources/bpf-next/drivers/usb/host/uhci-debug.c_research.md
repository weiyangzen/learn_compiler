# Research: sources/bpf-next/drivers/usb/host/uhci-debug.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-debug.c`
Dynamic-debug and debugfs support for UHCI schedule introspection, with printers for TDs/QHs/URBs/root-hub state and a large synthesized schedule dump via `uhci_sprint_schedule()`. It depends entirely on `uhci-hcd.h` types/macros and only compiles to meaningful output under `CONFIG_DYNAMIC_DEBUG` and optionally `CONFIG_DEBUG_FS`; otherwise most helpers collapse to stubs. Integration role is diagnostics for queue/link corruption, halted controller analysis, and runtime inspection; risks are debug-only buffer sizing/truncation, expensive traversal under lock, and output logic that assumes internal schedule invariants.
