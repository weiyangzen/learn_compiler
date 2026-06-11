# Research: sources/bpf-next/drivers/rapidio/rio_cm.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/rio_cm.c`
- Purpose: RapidIO Channelized Messaging driver providing userspace-visible channel semantics over RapidIO mailbox messages through a character device `rio_cm`.
- Important symbols: protocol enums `rio_cm_state`, `rio_cm_pkt_type`, `rio_cm_chop`; wire headers `rio_ch_base_bhdr` and `rio_ch_chan_hdr`; control objects `cm_dev`, `rio_channel`, `cm_peer`, `conn_req`; global channel registry `ch_idr`; core flows `riocm_ch_alloc/create/bind/listen/accept/connect/send/receive/close`; userspace ABI entrypoint `riocm_cdev_ioctl()`.
- Dependencies: depends on RapidIO mailbox APIs from `rio.c`, `rio_mport`/`rio_dev` lifecycle notifications via `class_interface` and `subsys_interface`, Linux `idr`, completions, workqueues, cdev/ioctl, and byte-order helpers (`htonl`, `ntohs` usage implied by included headers).
- Integration role: binds to local mports by reserving one inbound/outbound mailbox (`cmbox` module param), tracks remote message-capable peers discovered on the RapidIO bus, and exposes channel operations to userspace via ioctl-based structs from `linux/rio_cm_cdev.h`.
- Risks: TX path assumes `rio_add_outb_message()` copies buffers immediately; otherwise several `kfree()` sites would be invalid. Channel state changes span IDR locks, channel spinlocks, completions, and peer-removal paths, so teardown races are a major study area. RX userspace copy currently returns `min(msg.size, RIO_MAX_MSG_SIZE)` bytes, not the received header-declared length.
- Study notes: split the code into three layers when reading: wire protocol handling, channel state machine, and userspace cdev ABI. `riocm_remove_dev()` and `riocm_remove_mport()` are the important cleanup paths for race analysis.
