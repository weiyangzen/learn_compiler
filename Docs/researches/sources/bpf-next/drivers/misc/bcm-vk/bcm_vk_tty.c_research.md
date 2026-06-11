# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_tty.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_tty.c`
- Purpose: exposes BAR1-backed tty channels as Linux TTY devices, using either IRQ-driven or timer-polled work to move bytes between circular buffers and the tty layer.
- Key symbols: BAR offset macros derive per-channel MMIO locations; `bcm_vk_tty_wq_handler()` drains firmware-to-host circular buffers into `tty_insert_flip_char()` and updates read indices; `bcm_vk_tty_write()` pushes bytes host-to-card and rings a TTY doorbell; `bcm_vk_tty_init/exit()` register/unregister the tty driver and per-port devices.
- Dependencies/integration: relies on `struct bcm_vk`/`struct bcm_vk_tty` definitions from `bcm_vk.h`, Linux tty core APIs, MMIO access helpers, workqueues, and a fallback polling timer when IRQ mode is unavailable.
- Risks: `write_room()` simply returns `to_size - 1` and does not inspect firmware read position, so it reports nominal capacity rather than actual free space. Read-side corruption is only logged on invalid `wr`; no recovery beyond skipping.
- Study notes: open captures BAR-backed queue sizes and indices from device shadow registers; close stops polling when last opener leaves; `bcm_vk_tty_terminate_tty_user()` forcibly kills attached user processes.
