# Research: sources/bpf-next/drivers/input/keyboard/hil_kbd.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/hil_kbd.c`
- Purpose: serio driver for HP-HIL keyboards and pointing devices/tablets, including discovery via HIL command records and runtime packet decoding.
- Important symbols/config: `struct hil_dev`; packet accumulator `data[]` with `idx4`; discovery buffers `idd/rsc/exd/rnm`; keyboard tables `hil_kbd_set1`, `hil_kbd_set3`; mode split between `hil_dev_handle_kbd_events()` and `hil_dev_handle_ptr_events()`.
- Dependencies/integration: depends on HIL protocol definitions from `linux/hil.h`, serio transport, completions for command responses, and input core registration.
- Risks: discovery is synchronous and depends on command-response packets arriving correctly; combo devices are rejected; Set 2 keyboard translation is effectively user-defined/not populated here; pointer decoding assumes HIL metadata correctly describes axis width/count and button encoding.
- Study notes: the interrupt handler reconstructs 32-bit HIL packets a byte at a time; keyboard setup enables HIL autorepeat with `HIL_CMD_EK1`; pointer setup distinguishes absolute vs relative devices and remaps mouse buttons to left/middle/right when appropriate.
