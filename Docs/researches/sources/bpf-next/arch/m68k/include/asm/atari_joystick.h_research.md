# Research: sources/bpf-next/arch/m68k/include/asm/atari_joystick.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/atari_joystick.h`
- Public Atari joystick driver interface: init/interrupt entry points, exported mouse-button state, and `struct joystick_status` with readiness/activity flags and a wait queue.
- Integration role is between low-level IKBD/joystick code and higher input layers. Dependency note: `wait_queue_head_t` is used without including its defining header here, so include order matters.
