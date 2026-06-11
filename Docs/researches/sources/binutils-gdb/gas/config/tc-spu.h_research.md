# Research: sources/binutils-gdb/gas/config/tc-spu.h

Source group: `group-000201-f2768fed6b28`
Grouped report: `Docs/researches/groups/group-000201-f2768fed6b28_research.md`

## `sources/binutils-gdb/gas/config/tc-spu.h`
- Purpose: target header wiring SPU into GAS.
- Important symbols/configuration: sets `TARGET_FORMAT`, `TARGET_ARCH`, `TARGET_NAME`, big-endian byte order, and `WORKING_DOT_WORD`. `struct tc_fix_info` extends `fixS` with `arg_format` and `insn_tag`, initialized by `TC_INIT_FIX_DATA`.
- Dependencies: includes `opcode/spu.h` for instruction enums like `M_BRSL`/`M_BRASL` and uses BFD relocation constants in `tc_fix_adjustable` and `TC_FORCE_RELOCATION`.
- Integration role: preserves relocations for call/tail-call style branches and SPU PPU/PIC relocations, disables symbol adjustment for function and PPU references, overrides `md_operand` to recognize `@ppu`, and installs `spu_handle_align` via `HANDLE_ALIGN`.
- Risks: relocation-retention policy is encoded in macros, so behavior depends on correct `insn_tag` propagation from `tc-spu.c`. The `md_operand` hook rewrites `@ppu` operands into absolute-section symbol expressions, which is easy to miss when tracing expression parsing.
- Study notes: read alongside `tc-spu.c`; this file mostly declares policy, while implementation lives there. `MAX_MEM_FOR_RS_ALIGN_CODE` matches the custom NOP-pattern aligner.
