# Research: sources/bpf-next/arch/m68k/include/asm/atarikb.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/atarikb.h`
- Declares the Atari intelligent keyboard (IKBD) control API for mouse/joystick mode changes and input polling, plus callback hooks for MIDI, keyboard, and mouse consumers.
- Integration role is a narrow platform service boundary between low-level keyboard serial handling and input or MIDI drivers. The hook variables show this code predates modern notifier/input abstractions.
