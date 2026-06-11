# Research: sources/bpf-next/drivers/mtd/devices/docg3.h

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/devices/docg3.h`
- Purpose: private hardware-definition header for DiskOnChip G3, including flash layout, ECC constants, register offsets, command/sequence opcodes, status bits, private structs, and tracepoint definition.
- Important symbols: geometry/layout macros like `DOC_LAYOUT_PAGE_SIZE`, `DOC_LAYOUT_OOB_SIZE`, `DOC_LAYOUT_BLOCK_SIZE`, BCH parameters (`DOC_ECC_BCH_*`), register/command constants, `struct docg3_cascade`, `struct docg3`, and `TRACE_EVENT(docg3_io, ...)`.
- Dependencies: MTD core types and Linux tracepoint infrastructure; build also depends on the Makefile’s extra include path so `TRACE_INCLUDE_FILE docg3` resolves correctly.
- Integration role: every docg3 source path uses this header as the authoritative ABI for register programming and page/OOB layout.
- Risks and study notes: this file captures many magic constants from undocumented hardware, so it is the right place to study plane/page/block mapping and ECC coverage; any silicon/layout variation would ripple through nearly every command and offset calculation.
