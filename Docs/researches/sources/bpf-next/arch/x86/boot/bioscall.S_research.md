# Research: sources/bpf-next/arch/x86/boot/bioscall.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/bioscall.S`
- Purpose: assembly “glove box” wrapper around BIOS interrupts that saves/restores full register state and copies register frames in/out of C structs.
- Important symbols/configuration: exported `intcall`; self-modified `INT` opcode at label `3`; 44-byte register frame copy.
- Dependencies/integration: matches `struct biosregs` layout in `boot.h`; used by real-mode C code such as A20/APM/video/memory probing.
- Integration role: isolates fragile BIOS side effects and provides a uniform C-callable BIOS interrupt interface.
- Risks: relies on exact stack/register layout and 16-bit execution mode; self-modifying code means code placement/execution assumptions matter; any drift between assembly frame order and `struct biosregs` is catastrophic.
- Study notes: it restores `ds`/`es` to `cs` after the interrupt to re-establish boot C environment invariants, then optionally copies output state into caller-provided storage.
