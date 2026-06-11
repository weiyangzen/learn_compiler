# Research: sources/binutils-gdb/gas/config/tc-xtensa.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/tc-xtensa.h`
Xtensa GAS backend interface header: it defines the relaxation state machine (`enum xtensa_relax_statesE`), per-fragment/per-fix/per-symbol metadata (`xtensa_frag_type`, `xtensa_fix_data`, `xtensa_symfield_type`, `xtensa_segment_info`), and the macro bridge from generic GAS hooks into `tc-xtensa.c`. Key dependencies are `xtensa-isa.h`, `xtensa-dynconfig.h`, ELF-only GAS/BFD types, and post-relax section renumbering via `bfd_map_over_sections`. Main risks are the dense multi-pass state encoding, `fr_var` dual use for growth vs. profile-like float data, many fixed-size arrays keyed by `MAX_SLOTS`, and cross-pass invariants that are only documented in comments; study this alongside `tc-xtensa.c` and literal/relaxation code.
