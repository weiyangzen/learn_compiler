## `sources/binutils-gdb/gas/config/tc-nds32.c`
Purpose: GAS backend for Andes NDS32. It owns target option parsing, pseudo-op expansion, instruction assembly, frag relaxation, relocation emission, ELF flag synthesis, mapping-symbol generation, and target-specific directives/sections.

Important symbols/configuration:
- Global mode/state: `enable_16bit`, `verbatim`, `nds32_pic`, `optimize`, `optimize_for_space`, `ict_flag`, `enable_relax_relocs`, `in_omit_fp`, `label_exist`.
- ISA/config knobs: `nds32_baseline`, `nds32_gpr16`, `nds32_fpu_*`, `nds32_abi`, plus toggleable extension flags (`nds32_mac`, `nds32_div`, `nds32_perf_ext`, `nds32_dsp_ext`, `nds32_zol_ext`, etc.).
- Relaxation data tables: `relax_table[]` for branch/jump/call growth patterns by range, `relax_ls_table[]` and `hint_map[]` for link-time relax-hint pattern recognition, `suffix_table[]` for `@GOT/@PLT/@TPOFF/...` parsing.
- Pseudo-op machinery: `nds32_pseudo_opcode_table[]` plus helpers like `do_pseudo_la_internal`, `do_pseudo_li_internal`, `do_pseudo_ls_bhw`, `do_pseudo_pushpop*`; many pseudo-ops expand recursively via `md_assemblef`.
- GAS directive table: `md_pseudo_table[]` adds NDS32-specific directives such as `.pic`, `.flag verbatim`, `.omit_fp_begin/end`, `.relax_hint`, `.ict_model`, `.sdata_*`, `.sbss_*`.

Dependencies:
- GAS core interfaces from `as.h`, `subsegs.h`, `dwarf2dbg.h`, `dw2gencfi.h`, `macro.h`, `hash.h`, `sb.h`.
- NDS32 assembler/opcode definitions from `opcodes/nds32-asm.h`, `opcode/nds32.h`.
- ELF/BFD relocation and flag constants from `elf/nds32.h` and `bfd/elf32-nds32.h`.
- Integration is callback-heavy: GAS enters through `md_begin`, `md_assemble`, `md_estimate_size_before_relax`, `md_convert_frag`, `nds32_apply_fix`, `tc_gen_reloc`, `md_finish`, `elf_nds32_final_processing`.

Integration role:
- `md_begin` initializes opcode parsing, register hashes, and relax lookup tables.
- `md_assemble` is the central dispatcher: detect pseudo-ops, assemble real instructions, select frag strategy, create fixups, and record relax relations.
- Relaxation is two-layered: assembler-time branch/16-bit relaxation via frags, plus link-time hint relocations via `nds32_elf_append_relax_relocs`.
- ELF output is finalized by `elf_nds32_final_processing`, which derives `e_flags` from used instructions/options.

Risks:
- Very stateful design: many file-scope globals influence parsing/emission, so directive ordering matters.
- Pseudo-op expansion and relax-hint recording rely on mutable linked lists (`relocs_list`, `nds32_relax_hint_current`) and manual lifetime management; comments already note missing frees for some structures.
- Relocation logic is dense and duplicated across many special cases (PIC, GOT, TLS, branch sizes); regressions are likely when adding new reloc kinds.
- Frag/address manipulation is subtle: alignment, label adjustment, 16-bit conversion, and branch growth all interact.
- Visible typo/quality issues exist (`. relax_code_size` spacing, several FIXME/obsolete comments), suggesting long-lived maintenance complexity.

Study notes:
- Best reading path: `md_begin` → option/directive parsing → `md_assemble` → `nds32_elf_record_fixup_exp` → relaxation (`md_estimate_size_before_relax` / `nds32_relax_frag` / `md_convert_frag`) → `nds32_apply_fix` / `tc_gen_reloc` / `elf_nds32_final_processing`.
- Treat `relax_table[]`, `hint_map[]`, and `relax_ls_table[]` as the ABI-critical core: they encode emitted instruction sequences and linker-visible relocation protocols.
- `verbatim` is important: compiler-generated assembly can suppress some pseudo rewrites/relax behavior.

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
