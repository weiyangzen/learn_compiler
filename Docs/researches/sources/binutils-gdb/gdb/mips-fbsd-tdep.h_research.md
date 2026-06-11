# Research: sources/binutils-gdb/gdb/mips-fbsd-tdep.h

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-fbsd-tdep.h`
- Purpose: public declarations for FreeBSD/MIPS regset supply/collect helpers shared across target code.
- Important symbols: `mips_fbsd_supply_fpregs`, `mips_fbsd_supply_gregs`, `mips_fbsd_collect_fpregs`, `mips_fbsd_collect_gregs`.
- Integration role: small ABI boundary allowing other FreeBSD/MIPS code to reuse the concrete register marshaling logic without re-declaring layouts.
- Dependencies: opaque `regcache` and `size_t`; implementation is entirely in `mips-fbsd-tdep.c`.
- Risks: header exposes only function prototypes, so callers must already know the exact kernel buffer layout and `regsize`.
- Study notes: useful as the narrowest entry point if tracing how FreeBSD MIPS regsets enter or leave GDB.
