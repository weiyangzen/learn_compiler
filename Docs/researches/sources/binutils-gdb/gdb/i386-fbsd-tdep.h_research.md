# Research: sources/binutils-gdb/gdb/i386-fbsd-tdep.h

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-fbsd-tdep.h`
- Purpose: small shared interface for FreeBSD x86 XSAVE/core support.
- Important symbols: `i386_fbsd_core_read_xsave_info`, `i386_fbsd_core_read_x86_xsave_layout`, `I386_FBSD_XSAVE_XCR0_OFFSET`, and exported `i386_fbsd_gregset`.
- Dependencies: `x86-xstate.h` for `x86_xsave_layout`, `regset.h`, BFD types.
- Integration role: bridges native code and target-dependent ABI code around FreeBSD core-file XSAVE parsing.
- Risks: the single constant `I386_FBSD_XSAVE_XCR0_OFFSET` is ABI-critical; wrong values would silently mis-describe target register sets.
- Study notes: the comment states FreeBSD cores store an XSAVE note matching Linux layout, which explains why Linux-style XSAVE parsing helpers are reused.
