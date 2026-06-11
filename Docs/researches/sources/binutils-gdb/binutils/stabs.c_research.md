# Research: sources/binutils-gdb/binutils/stabs.c

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/stabs.c`
Purpose: full stabs debug-info parser for binutils’ internal `debug_*` abstraction, covering symbol records, type records, C++ method/type encodings, XCOFF builtins, and include-file state. Core state lives in `struct stab_handle`; main entrypoints are `start_stab`, `parse_stab`, and `finish_stab`.

Important symbols/configuration: `parse_stab_string` handles symbol-class letters; `parse_stab_type` and helpers build `debug_type` graphs; `stab_find_slot`/`stab_record_type` maintain per-file type-number maps; `stab_demangle_*` decodes GNU old-style and g++ V3 ABI argument types. It depends heavily on `bfd` symbol/section metadata, `debug.h`/`budbg.h` constructors, `libiberty` allocation/demangling, and stab constants from `aout/stab_gnu.h`.

Integration role: this is the bridge from raw stab records emitted by object formats into binutils’ generic debug model used by higher-level consumers. It also preserves cross-CU/include type numbering via `N_BINCL`/`N_EXCL` bookkeeping and compensates for compiler dialect differences (gcc, SunPRO, XCOFF).

Risks/study notes: the parser is deliberately permissive and filled with format-specific heuristics; malformed input can trigger many warning paths and a few hard `fatal`/`abort` cases in unexpected demangler states. Size/sign assumptions are target-approximate in places (`int`/`long double` guesses, range-type heuristics), so this file is best studied as compatibility code rather than a spec-pure decoder.
