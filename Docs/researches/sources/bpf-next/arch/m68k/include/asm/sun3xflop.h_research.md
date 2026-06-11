# Research: sources/bpf-next/arch/m68k/include/asm/sun3xflop.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/sun3xflop.h`
Purpose: Sun3x-specific floppy-controller implementation helpers embedded in a header. Key symbols: FDC/FCR constants, `sun3xflop_hardint()`, `sun3xflop_init()`, `sun3x_eject()`, static `sun3x_fdc` state. Integration/risk/study: tightly coupled to global floppy core symbols and hardware MMIO; because real code lives in a header, inclusion context matters and debugging is harder.
