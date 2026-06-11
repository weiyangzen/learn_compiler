# Research: sources/binutils-gdb/gdb/mips-netbsd-tdep.h

Source group: `group-000331-9266fdea9766`
Grouped report: `Docs/researches/groups/group-000331-9266fdea9766_research.md`

## `sources/binutils-gdb/gdb/mips-netbsd-tdep.h`
- Purpose: declarations for NetBSD/MIPS native/core register marshaling helpers.
- Important symbols: `mipsnbsd_supply_reg`, `mipsnbsd_fill_reg`, `mipsnbsd_supply_fpreg`, `mipsnbsd_fill_fpreg`.
- Integration role: bridge between `mips-netbsd-nat.c` ptrace code and the ABI-aware register layout logic in `mips-netbsd-tdep.c`.
- Dependencies: opaque `regcache` types only; no layout constants are exposed here.
- Risks: callers must supply raw kernel buffer shapes correctly; header itself provides no guardrails.
- Study notes: very small surface area; almost all substantive behavior is in the `.c` file.
