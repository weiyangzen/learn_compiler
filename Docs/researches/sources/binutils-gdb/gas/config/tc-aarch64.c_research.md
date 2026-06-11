# Research: sources/binutils-gdb/gas/config/tc-aarch64.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/tc-aarch64.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-aarch64.c/chunk-924a16b1ebbc-00001-of-00002_research.md` |
| 2 | 262144-337905 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-aarch64.c/chunk-924a16b1ebbc-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-924a16b1ebbc-00001-of-00002`

## `sources/binutils-gdb/gas/config/tc-aarch64.c` (chunk `924a16b1ebbc-00001-of-00002`)

Purpose: this chunk is the core front half of the GAS AArch64 backend. It defines target state, register/operand parsing, target pseudo-ops, literal-pool handling, relocation parsing/selection, operand diagnostics, and the main `md_assemble` flow that turns one assembly line into encoded AArch64 instruction bytes plus fixups.

Important symbols and configuration:
- Target/ABI state:
  - `cpu_variant`, `mcpu_cpu_opt`, `march_cpu_opt`, `cpu_default` drive ISA feature selection.
  - `enum aarch64_abi_type`, `aarch64_abi`, `ilp32_p`, `llp64_p` control ABI-specific behavior.
  - ELF-only globals such as `GOT_symbol`, `default_arch`, SFrame/CFI registers, and mapping-symbol support are compiled conditionally.
- Per-instruction state:
  - `struct reloc`, `struct aarch64_instruction`, global `inst`, and `insn_sequence` accumulate parse results, pending fixups, and literal-pool requests.
  - `reset_aarch64_instruction`, `aarch64_set_gas_internal_fixup`, `assign_imm_if_const_or_fixup_later` are central for deferred encoding/fixup behavior.
- Register/type system:
  - `AARCH64_REG_TYPES` macro expands into `aarch64_reg_type`, bitmasks, and `reg_type_masks`.
  - `reg_entry`, `reg_names[]`, `parse_reg`, `parse_typed_reg`, `parse_vector_reg_list`, `parse_reg_with_qual` implement rich parsing for GPR, FP/SIMD, SVE, SME, ZA, PN, and ZT0 forms.
  - `vector_type_el`, `vectype_to_qualifier`, and suffix/index parsing encode `.b/.h/.s/.d/.q`, predication `/z` `/m`, and element indexing.
- Relocations:
  - `reloc_table[]` maps textual modifiers like `:lo12:`, `:pg_hi21:`, `:tlsdesc:` to BFD relocation kinds.
  - `find_reloc_table_entry`, `aarch64_force_reloc`, `process_movw_reloc_info`, `ldst_lo12_determine_real_reloc_type` normalize pseudo-relocs into exact backend/linker fixups.
- Directives/pseudo-ops:
  - `md_pseudo_table[]` wires `.req`, `.unreq`, `.ltorg`, `.pool`, `.cpu`, `.arch`, `.inst`, `.tlsdesc*`, `.variant_pcs`, `.word/.xword`, PE-specific `.secrel32/.secidx`, etc.
  - Literal pools are managed by `literal_pool`, `find_or_make_literal_pool`, `add_to_lit_pool`, `s_ltorg`.
- Diagnostics:
  - Low-cost parse-time error capture uses `inst.parsing_error` plus helpers like `set_expected_reg_error`, `set_fatal_syntax_error`, `first_error_fmt`.
  - Multi-template error reporting is aggregated in `operand_error_report`; `better_error_p` and `output_operand_error_report` try to choose the most useful final message.
- Main assembly path:
  - `md_assemble` does mnemonic lookup, template iteration, operand parsing, “programmer-friendly” fixups, libopcodes encoding, CPU feature validation, fixup emission, and dwarf/ginsn hooks.
  - `parse_operands` is the dominant dispatcher over `AARCH64_OPND_*` kinds and covers normal A64, SVE, SME, system-register, relocation, and special addressing syntaxes.

Dependencies and integration role:
- This file sits between GAS generic machinery and AArch64 libopcodes/BFD definitions.
- It depends heavily on GAS internals (`expression`, `frag_*`, symbols, sections, pseudo-op dispatch, diagnostics), BFD relocation enums, and libopcodes AArch64 metadata/helpers such as `aarch64_opcode_encode`, operand qualifier logic, system-register tables, and feature checks.
- ELF integration is substantial: mapping symbols (`$x`, `$d`), TLS/TLSDESC directives, `.variant_pcs`, DWARF CFI, SFrame/SCFI, and synthesized ginsns.
- PE/COFF paths are also present for section-relative emission.

Risks and tricky areas:
- The parser is extremely stateful: global `inst`, `input_line_pointer`, `last_label_seen`, per-segment `mapstate`, and literal-pool globals make behavior order-sensitive.
- Error handling is intentionally cheap and merged across opcode templates; changing parser helpers can easily degrade diagnostic quality.
- Addressing and relocation parsing have many coupled special cases; `BFD_RELOC_AARCH64_GAS_INTERNAL_FIXUP` and pseudo-reloc rewriting are easy places for silent regressions.
- Register parsing for SVE/SME/ZA mixes suffixes, indexes, register lists, and optional operands; edge cases are guarded by many hand-coded checks rather than a single grammar.
- Literal-pool behavior depends on section/subsection and manual `.ltorg`; overflow or wrong pool placement can surface late.
- Several “programmer-friendly” rewrites intentionally diverge from preferred architectural syntax, so parse success does not imply the original textual form was canonical.

Study notes:
- Best reading path in this chunk:
  1. Data model: `aarch64_instruction`, `reg_entry`, `vector_type_el`, `reloc_table_entry`.
  2. Primitive parsers: expressions, registers, vector types, shifts, addresses.
  3. `parse_operands` switch over `AARCH64_OPND_*`.
  4. `programmer_friendly_fixup`, `do_encode`, `output_inst`, `md_assemble`.
  5. Directive/literal-pool/mapping-symbol helpers.
- The chunk already shows the file’s architecture clearly: parse into a rich IR, optionally rewrite it, let libopcodes validate/encode, then emit fixups and target-specific metadata.
- This is only a partial view of the source file; later hooks such as relaxation/fixup application are not visible here, so relocation and encoding behavior should be interpreted as front-end preparation only.

### Chunk 2: `chunk-924a16b1ebbc-00002-of-00002`

## Partial file: `sources/binutils-gdb/gas/config/tc-aarch64.c`

This chunk is the AArch64 GAS target backend’s mid/lower layer: it finalizes fragments, resolves immediate-only fixups, encodes many relocation forms, initializes target lookup tables, and parses AArch64-specific CLI/directive state. It sits between generic GAS machinery (`fragS`, `fixS`, DWARF CFI, BFD relocations, symbol tables) and AArch64-specific opcode/feature metadata.

**Purpose and integration role**
- Alignment/frag handling: `md_estimate_size_before_relax`, `md_section_align`, `aarch64_handle_align`, and `aarch64_init_frag` adapt generic GAS fragment emission to AArch64 instruction alignment and ELF mapping-symbol rules.
- Debug/unwind integration: `tc_aarch64_frame_initial_instructions`, `tc_aarch64_regname_to_dw2regnum`, and `aarch64_dwarf2_addr_size` bridge AArch64 register/address conventions into DWARF2 CFI/unwind encoding.
- Fixup/relocation pipeline: `md_pcrel_from_section`, `fix_insn`, `fix_mov_imm_insn`, `try_to_encode_as_unscaled_ldst`, `md_apply_fix`, `tc_gen_reloc`, `cons_fix_new_aarch64`, and `aarch64_fix_adjustable` form the core assembly-time encoding and relocation handoff path.
- Target init/config: `md_begin`, `aarch64_after_parse_args`, `md_parse_option`, `.cpu/.arch/.arch_extension` parsers, and large CPU/arch/feature tables establish ABI, endian, CPU feature sets, hash tables, and object format selection.
- ELF/COFF finalization: `elf64_aarch64_target_format`, `coff_aarch64_target_format`, `aarch64_cleanup`, `check_mapping_symbols`, and `aarch64_adjust_symtab` handle late object-format cleanup.

**Important symbols and configuration**
- ABI/object-format state:
  - `aarch64_abi`, with defaults chosen in `aarch64_after_parse_args`.
  - `ilp32_p`, `llp64_p`, `target_big_endian`, `use_big_obj`.
  - ELF SFrame helpers: `aarch64_support_sframe_p`, `aarch64_sframe_get_abi_arch`, and ELF-only CFA register globals set in `md_begin`.
- Instruction/fixup machinery:
  - `fixS::tc_fix_data.inst` carries deferred `aarch64_inst` state into `fix_insn`.
  - `AARCH64_OPND_*` drives operand-specific post-parse encoding.
  - `BFD_RELOC_AARCH64_*` switch arms in `md_apply_fix` distinguish locally encodable fixups from ones that must survive to the object file.
  - `AARCH64_PCREL_OFFSET` centralizes PC-relative base adjustment.
- Parser/lookup tables:
  - Hash tables like `aarch64_ops_hsh`, `aarch64_reg_hsh`, `aarch64_cond_hsh`, `aarch64_shift_hsh`, plus system-register/hint/barrier tables.
  - Static option tables: `aarch64_opts`, `aarch64_long_opts`, `aarch64_cpus`, `aarch64_archs`, `aarch64_features`, `aarch64_dependencies`, `aarch64_abis`.

**Key behaviors**
- `aarch64_handle_align` emits zero bytes up to instruction-word alignment, then repeats the 4-byte little-endian AArch64 NOP (`d503201f`), matching executable alignment semantics.
- `try_to_encode_as_unscaled_ldst` is a user-friendly fallback: if a scaled LDR/STR immediate cannot encode, the assembler attempts LDUR/STUR-style unscaled encoding when legal.
- `fix_mov_imm_insn` enforces MOV alias selection rules: prefer MOVZ, then MOVN, then ORR, with SP/ZR restrictions respected.
- `fix_insn` handles non-linker fixups for immediate-bearing aliases and addressing forms; `md_apply_fix` handles the broader relocation universe, including TLS/TLSDESC and MOVW group relocations.
- `tc_gen_reloc` converts GAS fixups into BFD reloc entries and adjusts addends differently for RELA vs REL.
- Feature parsing is dependency-aware:
  - `aarch64_feature_enable_set` and `aarch64_feature_disable_set` compute transitive dependency closures.
  - `aarch64_update_virtual_dependencies` derives virtual/composite features.
  - `aarch64_parse_features` enforces “add extensions before remove extensions” ordering and has special-case SME/SVE/SVE2 compatibility handling.

**Dependencies visible in this chunk**
- Generic GAS/BFD infrastructure: `fragS`, `fixS`, `segT`, `asection`, `arelent`, `bfd_set_arch_mach`, `bfd_reloc_type_lookup`, `symbol_*`, `fix_new_exp`, `as_bad_where`, `notes_alloc`.
- AArch64 opcode metadata/helpers: `aarch64_opcode_table`, `aarch64_get_opcode`, `aarch64_replace_opcode`, `aarch64_opcode_encode`, operand index helpers, immediate encoders like `encode_addsub_imm`, `encode_movw_imm`, `encode_branch_ofs_26`, etc.
- ELF mapping-symbol and SFrame helpers: `mapping_state_2`, `insert_data_mapping_symbol`, `elf_adjust_symtab`, `SFRAME_*`.
- Static architecture metadata arrays: system registers, barrier/hint options, condition codes, register names, CPU/arch/feature tables.

**Risks and edge cases**
- Fixup correctness is highly table-driven; subtle operand/opcode mismatches can surface as late `gas_assert`s rather than graceful diagnostics.
- The MOVW/TLS relocation handling mixes local encoding with forced linker-visible relocations; REL vs RELA behavior is easy to break.
- Feature parsing has intentional special cases around SME/SVE/SVE2; future ISA additions could interact badly if dependency tables are incomplete.
- `get_upper_str` allocates per inserted uppercase alias and this chunk shows no freeing path; likely acceptable for assembler lifetime, but worth noting as init-time heap growth.
- `aarch64_handle_align` assumes instruction stream is always little-endian for NOP bytes, which is correct for AArch64 instruction encoding but non-obvious beside big-endian target support.

**Study notes**
- Read this chunk alongside earlier parsing/codegen parts of `tc-aarch64.c`; many helpers referenced here (`parse_reg`, `aarch64_force_relocation`, opcode encoders) are defined elsewhere in the same file or adjacent AArch64 opcode sources.
- The biggest conceptual seams are:
  - parse-time instruction representation vs fixup-time re-encoding,
  - local fixup resolution vs emitted relocation preservation,
  - ISA/CPU feature selection vs instruction admission/error reporting.
- For debugging assembler behavior, start from `md_apply_fix` for relocation/immediate issues and from `md_begin` plus `aarch64_parse_features` for option/feature-gating issues.
