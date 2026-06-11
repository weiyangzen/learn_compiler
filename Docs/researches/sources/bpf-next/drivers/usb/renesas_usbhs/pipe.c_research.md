# Research: sources/bpf-next/drivers/usb/renesas_usbhs/pipe.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/pipe.c`
- Purpose: controller pipe allocator/configurator, including register programming, PID/STALL control, buffer setup, data toggle handling, and DCP helpers.
- Important symbols/config: `usbhs_pipe_malloc/free()`, `usbhs_pipe_config_update()`, `usbhs_pipe_enable/disable/stall()`, `usbhs_pipe_set_trans_count_if_bulk()`, `usbhs_pipe_clear_without_sequence()`, DCP helpers, and pipe probe/remove/init.
- Dependencies/integration: shared foundation for both host and gadget data paths; `fifo.c` depends on FIFO/pipe association and running/accessibility helpers.
- Risks/study notes: register access is order-sensitive and often requires `PIPESEL` selection plus busy polling; random PIPEnTRN/TRE register layout is hardcoded via switch statements; toggle/BFRE preservation is subtle and easy to break.
