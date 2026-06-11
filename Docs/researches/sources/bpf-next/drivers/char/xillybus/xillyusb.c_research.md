# Research: sources/bpf-next/drivers/char/xillybus/xillyusb.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillyusb.c`
- Purpose: USB transport and protocol implementation for XillyUSB, parallel to but separate from the PCIe/OF Xillybus core.
- Important symbols/config: major building blocks are `xillyfifo` (software ring), `xillyusb_endpoint` (USB endpoint + URB queues), `xillyusb_channel`, and `xillyusb_dev`; protocol uses control/data opcodes like `OPCODE_REQ_IDT`, `SET_CHECKPOINT`, `SET_PUSH`, `EOF`, `REACHED_CHECKPOINT`.
- Dependencies/integration: uses the shared class helper for device nodes, but implements its own discovery, buffering, open/read/write/flush/seek/poll semantics, workqueues, krefs, and soft-unbind disconnect handling. Base transport assumes one BULK OUT message endpoint and one BULK IN data endpoint, with per-channel BULK OUT endpoints for downstream data.
- Risks/study notes: this file carries most of the complexity in the USB variant: URB lifetime, endpoint quiescing, cross-thread error propagation via `report_io_error()`, checkpoint-based flush semantics, and FIFO backpressure. Nonblocking support is intentionally restricted for synchronous streams, and disconnect relies on explicit quiesce because `.soft_unbind = 1`.
