# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-input.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-input.c`
- Purpose: AU0828 remote-control support, currently via AU8522’s built-in IR receiver and `rc-core`.
- Important symbols: `struct au0828_rc`, AU8522 register access helpers, raw decoder poller `au0828_get_key_au8522()`, delayed-work loop `au0828_rc_work()`, and registration/suspend/resume helpers.
- Dependencies/integration: rides on the AU0828 I2C adapter and exports raw IR events into `rc-core`. Integrated conditionally from core depending on board flags and `CONFIG_VIDEO_AU0828_RC`.
- Risks: decoding works around a hardware bug by synthesizing the first pulse based on inferred NEC/RC5 framing; only those protocols are explicitly supported by that hack. Polling continues on a timer, so disconnect-state checks are important.
- Study notes: registration probes I2C address `0x47`; supported keymap is board-specific, with visible handling for Hauppauge boards.
