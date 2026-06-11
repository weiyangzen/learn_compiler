# Research: sources/bpf-next/drivers/video/fbdev/i740_reg.h

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/i740_reg.h`
- Register map header for Intel i740: VGA extension ports, PLL/DDC registers, cursor registers, FIFO controls, interrupts, and 2D BitBLT command/register definitions.
- Integration role is foundational ABI: `i740fb.c` uses these constants to synthesize VGA state, set clocks, drive DDC over GPIO-like registers, and program blanking/start address/fifo watermarks.
- Study note: this header captures both classic VGA indexed-register space and memory-mapped acceleration registers, so it is the key cross-reference when reading `i740fb.c`’s mixed MMIO/VGA programming style.
