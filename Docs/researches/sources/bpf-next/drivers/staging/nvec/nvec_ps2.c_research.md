# Research: sources/bpf-next/drivers/staging/nvec/nvec_ps2.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec_ps2.c`
- Purpose: NVEC PS/2 mouse child driver that bridges EC mouse traffic into the serio subsystem.
- Key symbols: `ps2_startstreaming()`, `ps2_stopstreaming()`, `ps2_sendcommand()`, `nvec_ps2_notifier()`, `nvec_mouse_probe()/remove()`, global `ps2_dev`.
- Dependencies/integration: registers a `serio` port, sends/receives NVEC PS/2 commands through the core transport, and feeds bytes to `serio_interrupt()`.
- Risks: again uses a singleton global state; RX parser assumes fixed message layouts for `NVEC_PS2_EVT` and `NVEC_PS2`; PM suspend/resume simply reissues disable/enable and streaming commands with no deeper recovery.
- Study notes: `AUTO_RECEIVE_N` is set to a fixed `PACKET_SIZE` of 6 bytes, matching typical PS/2 packet streaming expectations.
