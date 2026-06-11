# Research: sources/bpf-next/drivers/video/fbdev/hecubafb.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/hecubafb.c`
- Monochrome deferred-I/O fbdev driver for Hecuba/Apollo e-paper hardware; framebuffer writes land in system RAM and deferred callbacks push a full-screen image to a board-specific low-level transport.
- Important integration point is `struct hecuba_board` from `<video/hecubafb.h>`: this file is board-agnostic and only knows `set_data`, `set_ctl`, `wait_for_ack`, `init`, and optional `remove`; `apollo_send_command()`/`apollo_send_data()` implement the device protocol.
- Risks/study notes: every damage callback triggers a full-screen refresh, so partial updates are intentionally ignored; if `board->init()` fails after registration, the error path does not unregister the framebuffer or clean up deferred I/O; display dimensions and 1bpp layout are hardcoded (`600x800`).
