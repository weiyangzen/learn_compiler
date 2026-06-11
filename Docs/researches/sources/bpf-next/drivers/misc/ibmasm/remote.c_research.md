# Research: sources/bpf-next/drivers/misc/ibmasm/remote.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/remote.c`
- Purpose: decode service-processor remote mouse/keyboard events and inject them into Linux input devices.
- Important symbols/configuration: large `xlate`/`xlate_high` tables map protocol keysyms to Linux keycodes; `ibmasm_handle_mouse_interrupt()` drains the hardware queue; `send_mouse_event()` and `send_keyboard_event()` emit input events; `ibmasm_init_remote_input_dev()` registers one absolute mouse and one keyboard device.
- Dependencies/integration: consumes queue/register macros from `remote.h` and is triggered from `lowlevel.c` interrupt handler when mouse interrupts are pending.
- Risks/study notes: queue corruption protection is minimal: if reader/writer indices are out of bounds, the reader is reset to zero. The code handles both mouse and keyboard packets despite the function name being “mouse interrupt”.
