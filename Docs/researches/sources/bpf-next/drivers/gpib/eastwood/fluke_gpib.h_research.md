# Research: sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.h

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.h`
- Purpose: private header for the Fluke CB7210-based backend.
- Important symbols: `struct fluke_priv` extends `nec7210_priv` with MMIO resources, DMA channel, DMA buffer, and write-counter mapping; register/page enums define custom paged register access.
- Hardware definitions: `DATA_IN_STATUS` repurposes bit 7 of address register 0; `BUS_STATUS` bit enums decode inverted line state; `AUX_RTL2`, `AUX_NBAF`, `AUX_LO_SPEED`, `AUX_HI_SPEED` are board-specific/extended aux commands.
- Integration role: inline helpers provide the only safe access path to paged registers, using `register_page_lock` from `nec7210_priv`.
- Risks: accessors rely on exact page-in side effects, including “chip auto clears the page after a read”; misuse without the lock would corrupt register selection state.
- Study notes: the header shows why the `.c` file can reuse the generic NEC7210 engine: the main differences are register transport, custom status bits, and DMA side channels.
