# Research: sources/binutils-gdb/gprof/aarch64.c

Source group: `group-000451-57e7f1214911`
Grouped report: `Docs/researches/groups/group-000451-57e7f1214911_research.md`

## `sources/binutils-gdb/gprof/aarch64.c`

Purpose: AArch64-specific support for `gprof -c`, recovering static call arcs by scanning text for direct branch-and-link instructions.

- Important symbols:
  - `BRANCH_MASK` / `BRANCH_PATTERN` identify AArch64 `bl` encodings.
  - `aarch64_find_call(Sym *parent, bfd_vma p_lowpc, bfd_vma p_highpc)` is the only function here.

- Dependencies:
  - Uses `bfd_get_32` plus global `core_bfd`, `core_text_space`, and `core_text_sect->vma` to read instruction words from text.
  - Uses profiling/corefile subsystems: `get_symtab`, `hist_check_address`, `sym_lookup`, and `arc_add`.
  - Debug logging goes through `DBG(CALLDEBUG, ...)`.

- Integration role:
  - Walks a function’s instruction range, aligned to 4-byte boundaries, and adds call-graph arcs from `parent` to a resolved `child` when it sees a direct `bl` target landing exactly on a symbol start.
  - Intended as one architecture plug-in among others listed in `gprof` build sources.

- Behavior details:
  - Sign-extends the 26-bit branch immediate, shifts by 2, and computes `dest_pc = pc + offset`.
  - Only records a hit if the destination passes `hist_check_address`, resolves in the symbol table, and `child->addr == dest_pc`.

- Risks:
  - Recognizes only direct `bl`; indirect calls, veneers/PLT-style indirection, and nonstandard control-flow patterns are ignored.
  - Exact-address matching may miss calls into symbols with alternate entry points or mapping-symbol complications.
  - Raw instruction scanning assumes text is readable and mapped coherently via `core_text_space`.

- Study notes:
  - This file is intentionally small and architecture-local: compare it with sibling arch files for the cross-architecture pattern.
  - The key logic is instruction decode plus symbol-table validation; there is no CFG recovery beyond that.
