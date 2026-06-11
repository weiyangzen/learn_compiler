# Research: sources/bpf-next/drivers/input/joystick/gamecon.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/gamecon.c`
- Purpose: broad parport console-controller driver covering NES/SNES/SNES mouse, N64, MultiSystem, PSX, and DDR pads, with optional N64 rumble support.
- Important symbols/config: module params `map`, `map2`, `map3` describe `<parport#,pad1..pad5>`; `enum gc_type` drives pad setup; protocol-specific helpers handle N64, NES/SNES, multisystem, and PSX. `gc_setup_pad()` tailors capabilities per slot.
- Dependencies/integration: exclusive parport device, timer-driven multiplexed polling, input devices per configured slot, `input_ff_create_memless()` for N64 rumble.
- Risks/study notes: N64 timing comments are strict and influence polling order; multiple protocols share one port and one timer, so regression risk is cross-protocol; PSX and N64 transport code manipulates port lines directly and is sensitive to delays and interrupt timing.
