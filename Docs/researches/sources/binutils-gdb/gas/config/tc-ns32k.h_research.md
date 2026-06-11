# Research: sources/binutils-gdb/gas/config/tc-ns32k.h

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-ns32k.h`
Purpose: target header wiring ns32k into GAS, defining target format/endianness and extending frag/fix structures with ns32k-specific metadata.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_ns32k`, default `TARGET_FORMAT "a.out-pc532-mach"`, `TARGET_BYTES_BIG_ENDIAN 0`.
- `DEF_MODEC` / `DEF_MODEL`: default addressing-mode choices, with Sequent override support.
- `TC_CONS_FIX_NEW cons_fix_new_ns32k`, `TC_GENERIC_RELAX_TABLE md_relax_table`, `TC_PCREL_ADJUST`.
- `TC_FRAG_TYPE` stores opcode frag pointer/offset and `fr_bsr`.
- `TC_FIX_TYPE` stores opcode frag pointer, bitfield fixup pointer, opcode offset, `bsr`, and `fx_im_disp`.

Dependencies:
- `bit_fix.h` for `bit_fixS`.
- GAS/write-layer macros that consume `TC_FRAG_TYPE`, `TC_FIX_TYPE`, `TC_INIT_FIX_DATA`, and accessors.

Integration role:
- Supplies the per-frag/per-fix bookkeeping that `tc-ns32k.c` uses to compute pcrel values from instruction starts after relaxation.
- Declares the target `cons` fixup hook and advertises the relax table to generic GAS logic.

Risks:
- The custom fix/frag side data is mandatory for correctness; changes in accessor semantics would break pcrel/displacement behavior.
- Default format is `a.out`; if paired with incompatible environment assumptions elsewhere, relocation coverage may be limited.

Study notes:
- This header is small but structurally important: most ns32k complexity in the `.c` file depends on these extra fix/frag fields existing.
