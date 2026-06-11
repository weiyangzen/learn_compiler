# Research: sources/binutils-gdb/gas/config/tc-nds32.h

Source group: `group-000192-5e88e47ccfc7`
Grouped report: `Docs/researches/groups/group-000192-5e88e47ccfc7_research.md`

## `sources/binutils-gdb/gas/config/tc-nds32.h`
Purpose: target glue header wiring the NDS32 backend into GAS through macros, target hooks, frag metadata, relocation/relaxation enums, and helper structure declarations.

Important symbols/configuration:
- Target identity and defaults: `TARGET_ARCH`, ISA machine IDs (`ISA_V1/V2/V3/V3M`), `TARGET_BYTES_BIG_ENDIAN`, `LISTING_HEADER`.
- GAS hook bindings: macros redirect generic assembler hooks to NDS32 functions (`md_parse_option`, `TARGET_FORMAT`, `md_relax_frag`, `HANDLE_ALIGN`, `tc_fix_adjustable`, `tc_gen_reloc`-related hooks, macro hooks, alignment hooks, CFI hooks).
- Segment/frag metadata: `enum mstate`, `struct nds32_segment_info_type`, `enum FRAG_ATTR`, `struct nds32_frag_type`.
- Relaxation schema: `enum nds32_br_range`, `enum nds32_ramp`, `nds32_relax_fixup_info_t`, `nds32_cond_field_t`, `relax_info_t`, `enum nds32_relax_hint_type`, `struct nds32_relax_hint_table`.
- Size limits: `NDS32_MAXCHAR`, `MAX_RELAX_NUM`, `MAX_RELAX_FIX`.

Dependencies/integration:
- Assumes GAS internal types like `expressionS`, `segT`, `fragS`, `symbolS`, `fix`.
- Makes the backend behavior largely macro-driven; GAS core includes this header to specialize parsing, relaxation, relocation forcing, label handling, CFI defaults, and endian-sensitive output.
- Couples strongly to the implementation file by declaring the full callback surface used by GAS.

Risks:
- Macro-heavy integration obscures control flow; behavior is spread between GAS core and backend hooks.
- Relaxation contracts are ABI-sensitive: enums/bit flags in `enum nds32_ramp` and structs must stay synchronized with `tc-nds32.c`.
- There is at least one visible declaration mismatch/staleness risk: `extern void nds32_elf_frame_initial_instructions (void);` appears unused/inconsistent with implemented `tc_nds32_frame_initial_instructions`.
- Comments mark some interfaces as TODO/obsolete, indicating compatibility baggage.

Study notes:
- Use this header as the map of what GAS expects from the backend.
- The most important pieces for understanding codegen are `FRAG_ATTR`, `relax_info_t`, and the hook macros for alignment/relaxation/fixups.
- Read it alongside `tc-nds32.c`; alone it defines the protocol, not the behavior.
