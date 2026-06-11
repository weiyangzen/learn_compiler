# Research: sources/bpf-next/drivers/usb/misc/yurex.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/misc/yurex.c`
- Purpose: character-device USB driver for the Meywa-Denki/KAYAC YUREX device, supporting reads of a 64-bit counter and writes of simple command packets.
- Important symbols: `struct usb_yurex` owns interrupt/control URBs, DMA-coherent buffers, wait queue, async notification state, and `bbu` counter; command constants (`CMD_READ`, `CMD_SET`, `CMD_LED`, etc.) define a small device protocol; `yurex_interrupt` parses inbound reports and updates `bbu`; `yurex_write` formats outbound HID `SET_REPORT` control messages.
- Dependencies/integration: integrates with USB class-driver minor allocation via `usb_register_dev`, exposes `file_operations` (`open/read/write/fasync/release`), uses HID class control requests, and notifies readers via `SIGIO` plus wait queues.
- Risks/study notes: write path has protocol-sensitive byte packing and waits for `CMD_ACK` or timeout; disconnect path poisons URBs and flips `disconnected` under `io_mutex`; parser assumes fixed 8-byte reports and only lightly validates payload shape; `yurex_probe` allocates coherent DMA buffers and must unwind several staged resources cleanly.
