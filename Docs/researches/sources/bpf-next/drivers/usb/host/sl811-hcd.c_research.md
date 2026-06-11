# Research: sources/bpf-next/drivers/usb/host/sl811-hcd.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/sl811-hcd.c`
PIO-only USB 1.1 host controller driver for the Cypress/ScanLogic SL811HS, implementing packet setup (`setup_packet`, `in_packet`, `out_packet`, `status_packet`), one-bank scheduling (`start`, `start_transfer`), completion/error handling (`done`, `finish_request`), root-hub emulation (`sl811h_hub_*`), debugfs, and platform probe/remove/PM. Important state lives in `struct sl811` fields such as `port1`, `ctrl1`, `irq_enable`, `active_a`, async/periodic schedules, and stats; `sl811h_hc_driver` and exported `sl811h_driver` bind it into usbcore and board/platform glue. Dependencies are Linux USB HCD APIs, platform resources, timer/IRQ/debugfs infrastructure, and helpers/macros from `sl811.h`; visible risks are single-bank operation (`USE_B` off), several explicit quirks/TODOs, homegrown frame-time budgeting, timer-based recovery hacks (`QUIRK3`), incomplete PM hooks, and subtle concurrency around unlink/IRQ-driven completion.
