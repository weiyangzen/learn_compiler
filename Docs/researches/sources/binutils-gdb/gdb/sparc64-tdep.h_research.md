# Research: sources/binutils-gdb/gdb/sparc64-tdep.h

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/sparc64-tdep.h`
- Purpose: SPARC64 target header exposing constants, register numbers, ABI helpers, and OS-specific regmap externs.
- Important symbols: `BIAS` (`2047`) defines the 64-bit SPARC stack bias; `enum sparc64_regnum` and `enum sparc64_pseudo_regnum` establish raw/pseudo register numbering; `SPARC64_PSTATE_*` macros describe processor-state bits; function declarations export ABI init and gregset/fpregset translators.
- Dependencies: builds on `sparc-tdep.h` and forward declarations for frame/regcache/gdbarch types.
- Integration role: shared contract between generic SPARC64 code and OSABI overlays like Solaris, FreeBSD, and NetBSD.
- Risks: macro aliasing of `r_tstate_offset` and `r_fprs_offset` onto legacy names is convenient but couples this header tightly to `sparc_gregmap` field naming. Register numbering here must stay consistent with raw register name/type tables in `sparc64-tdep.c`.
- Study notes: treat this as the map for the rest of the SPARC64 target files; the pseudo-register enum values are offsets into the pseudo-register namespace, not absolute cooked regnums.
