# Research: sources/binutils-gdb/gdbserver/linux-aarch32-low.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch32-low.h`
- Declares AArch32/Linux regset helpers, breakpoint helpers, thumb-mode query, architecture init, and exported `regs_info_aarch32`.
- Integration role: shared bridge between pure AArch32 support and hybrid AArch64 server code that may debug compat-mode tasks.
- Risks/study notes: breakpoint-kind APIs mutate `CORE_ADDR *pcptr` for Thumb canonicalization, so callers must account for adjusted addresses.
