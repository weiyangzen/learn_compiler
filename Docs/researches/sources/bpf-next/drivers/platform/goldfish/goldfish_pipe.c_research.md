# Research: sources/bpf-next/drivers/platform/goldfish/goldfish_pipe.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/goldfish/goldfish_pipe.c`
- Purpose: high-throughput guest/emulator communication driver exposing `/dev/goldfish_pipe` for QEMU/Goldfish services.
- Important symbols: `goldfish_pipe_command` is the shared per-pipe command page; `goldfish_pipe_read_write()` pins user pages, coalesces adjacent physical pages into buffer vectors, issues `PIPE_CMD_READ/WRITE`, and waits on host wakeups for blocking I/O; device-level IRQ path fetches signalled pipe IDs into a shared page and wakes per-pipe wait queues.
- Dependencies/config: miscdevice, platform MMIO/IRQ resources, `pin_user_pages_fast()`, DMA-style physical page exposure, protocol constants from `goldfish_pipe_qemu.h`.
- Integration role: primary ABI between guest userspace and emulator-side pipe services, including open/poll/read/write semantics and shared-memory command transport.
- Risks: host sees guest physical addresses, so correctness depends on page pinning/unpinning discipline; uses `__pa()` on command/shared buffers and assumes page contiguity; pipe IDs index a dynamically resized array under spinlock; blocking behavior relies on emulator signaling correctness.
- Study notes: the architecture splits into per-pipe command pages plus a device-level signalled-pipe buffer; understanding interrupt flow is key to understanding the whole driver.
