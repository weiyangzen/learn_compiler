# Research: sources/bpf-next/arch/mips/include/asm/sn/io.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/io.h`
- Purpose: SGI SN I/O translation-table definitions for mapping hub big windows to I/O or memory spaces.
- Important symbols: `IIO_ITTE_*` fields, `IIO_ITTE_PUT`, `IIO_ITTE_DISABLE`, `IIO_IOPRB(_x)`.
- Integration: used by hub/bridge setup code to program outbound window translations.
- Risks/study notes: `IIO_ITTE_DISABLE` appears to pass arguments to `IIO_ITTE_PUT` in the wrong order, which is worth checking carefully before relying on it. Big-window and widget-field widths are architecture-specific.
