# Research: sources/bpf-next/drivers/input/mouse/atarimouse.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/atarimouse.c`
- Purpose: Atari m68k mouse driver that forwards already-decoded relative packets from low-level keyboard/ACIA support into the input subsystem.
- Important symbols/configuration: Module parameter `mouse_threshold[2]`; global `atamouse_dev`; `atamouse_interrupt(char *buf)` decodes button bits and `dx/dy`; `atamouse_open()` programs IKBD mouse mode and installs `atari_input_mouse_interrupt_hook`.
- Dependencies: Atari platform keyboard/mouse infrastructure from `<asm/atarikb.h>` and `<asm/atariints.h>`; input core; optional `FIXED_ATARI_JOYSTICK` path for third-button support.
- Integration role: Simpler than `amimouse`: there is no platform bus probe, just module init/exit with machine checks and a single globally registered input device.
- Risks/study notes: The driver assumes low-level code already handled framing and interrupt delivery. Because the hook is global, reasoning about concurrent users and teardown order matters more than packet parsing complexity.
