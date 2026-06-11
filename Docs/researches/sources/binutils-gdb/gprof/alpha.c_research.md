# Research: sources/binutils-gdb/gprof/alpha.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/alpha.c`
- Purpose: Alpha-specific static call discovery for `gprof`, scanning text bytes to infer arcs from machine instructions when dynamic arc data is absent/incomplete.
- Important symbols/config: `alpha_find_call`, opcode constants `OP_Jxx` and `OP_BSR`, jump function selectors, and static `indirect_child` used as a synthetic callee for indirect `jsr`/coroutine calls.
- Dependencies/integration: uses `core_bfd`, `core_text_space`, `core_text_sect`, `bfd_get_32`, `hist_check_address`, `sym_lookup`, `get_symtab`, and `arc_add`; `cg_arcs.c` calls the architecture hook via `find_call(...)` during call-graph assembly.
- Risks/study notes: only PC-relative `bsr` calls are resolved reliably, so inter-object or register-indirect calls collapse to `<indirect child>`; the displacement decode and `dest_pc - 8` allowance encode Alpha ABI/linker behavior; address validity depends on loaded text section layout.
