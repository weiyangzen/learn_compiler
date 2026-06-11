# Research: sources/elfutils/src/nm.c

Source group: `group-004719-2ee61976bf7a`
Grouped report: `Docs/researches/groups/group-004719-2ee61976bf7a_research.md`

## `sources/elfutils/src/nm.c`
- Purpose: `nm`-style symbol lister for ELF files and archives, with SysV/BSD/POSIX output modes and optional DWARF-assisted source/line annotations.
- Important symbols/configuration: global option state (`format`, `sort`, `radix`, `symsec_type`, `hide_*`, `print_size`, `print_armap`, `mark_special`); symbol carrier `GElf_SymX`; archive recursion in `handle_ar`; main symbol extraction/formatting in `show_symbols`; output helpers `show_symbols_sysv`, `show_symbols_bsd`, `show_symbols_posix`; sorting via `sort_by_name`/`sort_by_address`.
- Dependencies: `libelf/gelf`, `libdw`, internal `libeblP.h` and `libdwflP.h`, `color.h`, optional C++ demangling under `USE_DEMANGLE`; uses `Dwfl` for ET_REL DWARF relocation handling in SysV mode.
- Integration role: user-facing inspection tool. Compared with `objdump`, it focuses on symbol tables; compared with `elflint`, it is descriptive rather than validating.
- Risks: many static globals/callback globals make it stateful and non-thread-safe; `-a` is effectively a stub (`/* XXX */`); DWARF/source attribution exists only for SysV formatting and is best-effort; archive recursion and symbol sorting rely on repeated full scans.
- Study notes: the most interesting part is `show_symbols`, not `main`: it loads optional `SHT_SYMTAB_SHNDX`, filters symbols, optionally builds DWARF lookup trees, sorts, then dispatches formatting. `class_type_char` captures much of GNU `nm` compatibility behavior.
