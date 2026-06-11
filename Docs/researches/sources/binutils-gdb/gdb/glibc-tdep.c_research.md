# Research: sources/binutils-gdb/gdb/glibc-tdep.c

Source group: `group-000312-b6eb4dd60fbd`
Grouped report: `Docs/researches/groups/group-000312-b6eb4dd60fbd_research.md`

## `sources/binutils-gdb/gdb/glibc-tdep.c`
- Purpose: glibc-specific helper for skipping the dynamic linker’s PLT resolver trampoline during inferior execution.
- Important symbols/configuration: `glibc_skip_solib_resolver` looks up `_dl_runtime_resolve`, then `_dl_fixup` or legacy `fixup` in the same objfile, and if `pc` is at fixup entry returns `frame_unwind_caller_pc (get_current_frame ())` as the temporary breakpoint target.
- Dependencies: `frame.h`, symbol/minsym lookup (`symtab.h`, `symfile.h`, `objfiles.h`), and the public declaration in `glibc-tdep.h`.
- Integration role: used by infrun/solib stepping logic to hide one-time lazy binding internals from the user and continue at the real call return boundary.
- Risks: symbol-name heuristic is version-sensitive and glibc-specific; if linker internals rename again or differ per platform, skipping fails silently and GDB will stop inside resolver code.
- Study notes: pair this with `SKIP_SOLIB_RESOLVER` comments in `infrun.c`; note the code deliberately treats old and new glibc resolver symbol names.
