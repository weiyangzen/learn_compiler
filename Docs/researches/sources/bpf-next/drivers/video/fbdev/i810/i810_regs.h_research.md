# Research: sources/bpf-next/drivers/video/fbdev/i810/i810_regs.h

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/i810/i810_regs.h`
- Purpose: register and I/O port map for Intel 810/815 graphics/VGA blocks.
- Important symbols: MMIO offsets for rings, interrupts, clocks, overlay, display, cursor, and VGA register indices; these are the raw ABI that all i810 submodules program.
- Dependencies: included everywhere in the i810 driver stack.
- Integration role: hardware contract layer. The rest of the driver uses these constants rather than open-coded offsets.
- Risks/study notes: this is all magic-number territory; correctness depends on exact offsets and bit semantics from the PRM. There is at least one suspicious name typo (`BRO1` vs expected `BR01`), though it is harmless if unused.
