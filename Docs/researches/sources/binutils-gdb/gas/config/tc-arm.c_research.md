# Research: sources/binutils-gdb/gas/config/tc-arm.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/tc-arm.c`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-arm.c/chunk-d1fcb24147da-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-arm.c/chunk-d1fcb24147da-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-arm.c/chunk-d1fcb24147da-00003-of-00004_research.md` |
| 4 | 786432-965067 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-arm.c/chunk-d1fcb24147da-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d1fcb24147da-00001-of-00004`

## `sources/binutils-gdb/gas/config/tc-arm.c`
Partial view of the ARM GAS backend. This chunk sets up most of the assembler’s front-end state for ARM/Thumb parsing, ELF-specific metadata handling, literal-pool management, unwind directive support, operand parsing, and the first layer of ARM instruction encoding helpers.

**Purpose**
- Acts as the machine-dependent assembler implementation for ARM, spanning syntax policy, feature selection, pseudo-ops, operand parsing, relocation selection, literal pools, mapping symbols, unwind metadata, and instruction encoding.
- This chunk is mostly the “parse and prepare” half of the backend: it converts textual assembly into the internal `inst` structure, relocation records, literal-pool entries, and directive-driven side effects.

**Important symbols and configuration**
- `cpu_variant`, `selected_arch`, `selected_ext`, `selected_cpu`, `selected_fpu`, `selected_object_arch`: central feature-selection state derived from command-line options and directives like `.cpu`, `.arch`, `.fpu`, `.arch_extension`.
- `thumb_mode`, `unified_syntax`, `implicit_it_mode`, `codecomposer_syntax`: major parsing-mode switches that change accepted syntax and encoding behavior.
- `inst` (`struct arm_it`): the core mutable instruction-under-construction. It stores opcode bits, operand descriptors, relocations, vector type info, predication state, and parse/encode errors.
- `unwind`: ELF-only global state for EHABI unwind generation across `.fnstart`, `.save`, `.pad`, `.setfp`, `.fnend`, etc.
- `literal_pool` / `list_of_pools`: per-section/subsection constant-pool tracking for `=expr` pseudo-load lowering.
- `md_pseudo_table`: main pseudo-op registration point for ARM-specific directives such as `.arm`, `.thumb`, `.ltorg`, `.fnstart`, `.inst`, `.eabi_attribute`, `.float16_format`.
- Feature constants (`arm_ext_*`, `fpu_*`, `mve_ext`, `pacbti_ext`, etc.): declarative capability bits used throughout parse/encode validation.
- Hash tables like `arm_reg_hsh`, `arm_cond_hsh`, `arm_shift_hsh`, `arm_reloc_hsh`, `arm_barrier_opt_hsh`: fast lookup tables for registers, conditions, shifts, reloc suffixes, barrier options, etc.

**Dependencies visible in this chunk**
- GAS core: `as.h`, expression parsing, fragments, symbols, pseudo-op plumbing, diagnostics, `emit_expr`, `fix_new`, `frag_align`.
- BFD / binutils target data: relocations, ELF ARM flags, object attributes, section metadata.
- ARM opcode/cpu descriptions: `opcode/arm.h`, `cpu-arm.h`.
- DWARF/unwind/debug integration: `dwarf2dbg.h`, `dw2gencfi.h`, DWARF2 line recording for literal-pool entries.
- Extensive compile-time target branching via `OBJ_ELF`, `OBJ_COFF`, `TE_PE`, `TE_LINUX`, `TE_NetBSD`, `TE_VXWORKS`.

**Integration role**
- Bridges generic GAS expression/token infrastructure to ARM-specific semantics.
- Parses ARM/Thumb/VFP/Neon/MVE operands into normalized operand records.
- Chooses relocations for branches, literals, MOVW/MOVT halves, group relocations, TLS descriptors, and unwind tables.
- Emits ELF mapping symbols (`$a`, `$t`, `$d`) and EHABI unwind entries, which are ABI-relevant output, not just parser conveniences.
- Lowers pseudo-instructions like `adr`, `adrl`, and `ldr =expr` into encodable instruction+reloc or literal-pool form.

**Key implementation areas in this chunk**
- Expression parsing:
  - `my_get_expression` wraps generic `expression()` with ARM-specific prefix handling and bignum rejection rules.
  - `md_atof` handles ARM floating-point literal byte layout, including mixed-endian FP storage cases.
- Register/vector parsing:
  - `arm_reg_parse[_multi]`, `parse_typed_reg_or_scalar`, `parse_scalar`, `parse_vfp_reg_list`, `parse_neon_el_struct_list`.
  - Supports typed Neon aliases and indexed scalars from `.dn` / `.qn`.
- Addressing and immediates:
  - `parse_address_main`, `parse_shifter_operand`, `parse_half`, `parse_psr`, `parse_barrier`, `parse_tb`.
  - Group relocations are parsed directly in operands for ALU/LDR/LDRS/LDC forms.
- Directives and metadata:
  - mode switches (`.arm`, `.thumb`, `.code`, `.syntax`)
  - literal pools (`.ltorg`, `.pool`)
  - unwind/EHABI directives
  - EABI attributes and TLS descriptor labeling
  - CodeComposer-specific directives
- Encoding helpers:
  - immediate encoders (`encode_arm_immediate`, `encode_thumb32_immediate`)
  - address-mode encoders
  - early ARM instruction emitters like `do_adr`, `do_arit`, `do_branch`, `do_ldst`, `do_ldmstm`, `do_blx`, `do_co_reg`.

**Risks and complexity hotspots**
- Heavy global mutable state: `inst`, `unwind`, `thumb_mode`, `input_line_pointer`, feature globals, and per-segment state make control flow fragile and hard to reason about locally.
- Parser backtracking in `parse_operands` is subtle; optional operands can change diagnostics and accepted forms in non-obvious ways.
- Many behaviors depend on target macros and object format conditionals, so code paths differ substantially across ELF/COFF/PE and build targets.
- ABI-sensitive output is mixed into parser code: mapping symbols, unwind entries, EABI flags, literal-pool emission, and reloc choice all affect final binary semantics.
- Several warnings indicate architecturally unpredictable but still accepted encodings; correctness depends on callers distinguishing warning-worthy vs hard-error cases.
- Literal-pool deduplication and 8-byte constant splitting are delicate, especially with endianness and bignum handling.

**Study notes**
- Best reading order in this chunk:
  1. global feature/config state
  2. `md_pseudo_table`
  3. expression/register/address parsing helpers
  4. `parse_operands`
  5. encoding helpers like `encode_arm_*` and `do_*`
- `inst` is the main thread to follow: parse functions fill `inst.operands[]` and `inst.relocs[]`; encoder helpers translate that into `inst.instruction` and fixups.
- The `ldr =expr` path is especially important for understanding lowering decisions: `move_or_literal_pool` chooses between immediate materialization and literal-pool emission.
- ELF-only sections here are not ancillary; they are core to correct ARM ABI emission: unwind tables, mapping symbols, relocation forms, and object attributes.

### Chunk 2: `chunk-d1fcb24147da-00002-of-00004`

## `sources/binutils-gdb/gas/config/tc-arm.c`

- **Purpose:** This chunk is the core ARM-family instruction encoder layer for GAS. It takes parsed operands already stored in the global `inst` object and turns them into final ARM/Thumb/VFP/NEON/MVE instruction bit patterns, relocations, warnings, and architectural validity checks.

- **Important symbols and configuration:**
  - `inst`: central mutable assembly state; fields like `instruction`, `operands[]`, `relocs[]`, `error`, `is_neon`, and predication metadata are rewritten throughout.
  - CPU/mode gates: `selected_cpu`, `cpu_variant`, `thumb_mode`, `unified_syntax`, `warn_on_deprecated`.
  - Validation helpers/macros: `constraint(...)`, `reject_bad_reg`, `as_warn`, `as_tsktsk`, `first_error`.
  - ARM/Thumb encoding helpers: `encode_arm_addr_mode_*`, `encode_arm_cp_address`, `encode_arm_shifter_operand`, `encode_arm_shift`, `encode_branch`, `encode_thumb32_shifted_operand`, `encode_thumb32_addr_mode`, `encode_thumb2_multi`.
  - Relocation wiring is explicit and instruction-specific, e.g. `BFD_RELOC_ARM_T32_IMMEDIATE`, `BFD_RELOC_THUMB_PCREL_BRANCH*`, `BFD_RELOC_ARM_MOVW/MOVT`, `BFD_RELOC_ARM_SWI/HVC/SMC`.

- **Major functional areas visible in this chunk:**
  - ARM encoders for classic instructions: `do_mov`, `do_mov16`, `do_mrs/msr`, `do_mul/mull`, `do_pld/pli`, `do_push_pop`, `do_strex/strexd/stlex`, `do_sxt*`, saturation ops, endian ops, system ops.
  - VFP scalar encoders: `do_vfp_sp_*`, `do_vfp_dp_*`, load/store helpers, conversion helpers like `vfp_conv`.
  - Legacy ISA support: iWMMXt (`do_iwmmxt_*`) and XScale (`do_xsc_*`) encoders.
  - Thumb/Thumb-2 encoding framework:
    - `T16_32_TAB`, `thumb_op16[]`, `thumb_op32[]` define mnemonic-to-16b/32b opcode mappings.
    - `do_t_*` functions choose narrow vs wide encodings, set relaxations, and translate pseudo-forms.
    - Addressing and multi-register handling are centralized in `encode_thumb32_addr_mode` and `encode_thumb2_multi`.
  - Armv8.1-M / low-overhead loop support: `do_t_branch_future`, `v8_1_loop_reloc`, `do_t_loloop`.
  - NEON/MVE/VFP shared type system:
    - `NEON_ENC_TAB` maps overloaded mnemonic families to integer/float/scalar encodings.
    - `NEON_SHAPE_DEF`, `enum neon_shape`, `neon_shape_tab[]` define operand shape classes.
    - `enum neon_type_mask`, `neon_check_type`, `neon_select_shape`, `type_chk_of_el_type`, `modify_types_allowed` implement type inference/validation.
    - Shared fixup/availability helpers: `neon_dp_fixup`, `vfp_or_neon_is_neon`, `check_simd_pred_availability`.
  - MVE-specific encoders: many `do_mve_*` functions implement vector predication, tail predication, MVE load/store forms, scalar-register/vector-register hybrids, and Armv8.1-M condition handling.

- **Dependencies and integration role:**
  - This code assumes parsing is already done elsewhere; it consumes normalized operand flags like `isreg`, `isvec`, `isscalar`, `immisreg`, `preind`, `postind`, `writeback`, `shifted`.
  - It is tightly coupled to GAS relocation machinery and architecture feature tables/macros (`ARM_CPU_HAS_FEATURE`, `mark_feature_used`, feature constants like `mve_ext`, `fpu_vfp_ext_v1xd`, `arm_ext_v8_1m_main`).
  - It also manages predication state via `set_pred_insn_type`, `set_pred_insn_type_last`, `now_pred`, `inst.pred_insn_type`, which means encoding decisions affect later instruction legality inside IT/VPT blocks.

- **Risks / tricky behavior:**
  - Highly stateful: many handlers rewrite operands in-place, swap operands, or reinterpret mnemonics as aliases/pseudo-ops (`pkhtb`, `movs pc,lr`, `rsb #0 -> neg`, narrow/wide relaxation paths).
  - Narrow vs wide Thumb selection is spread across many conditions and depends on `unified_syntax`, IT-block state, relocation kind, register class, and explicit width suffixes.
  - Feature gating is subtle; many encoders allow syntax but warn about UNPREDICTABLE behavior rather than rejecting it.
  - NEON/MVE/VFP overlap is especially fragile: the same mnemonic family may dispatch differently based on operand shapes/types and predication state.
  - Type inference for NEON/MVE is nontrivial and can fail because of mixed mnemonic suffixes vs operand suffixes, optional operands, or inferred key types.

- **Study notes:**
  - Read this chunk in layers: Thumb dispatch tables and `do_t_*` helpers first, then the NEON shape/type system (`neon_select_shape`, `neon_check_type`), then MVE encoders.
  - Track how `inst.relocs[0].type` changes; reloc selection is often the real semantic output.
  - For debugging wrong encodings, inspect: operand normalization, feature bits, predication state, then the specific `do_*` encoder.
  - The NEON/MVE section is effectively a mini typechecker plus encoder DSL embedded in C; understanding `shape` and `type mask` logic is necessary before the later SIMD handlers make sense.

### Chunk 3: `chunk-d1fcb24147da-00003-of-00004`

## `sources/binutils-gdb/gas/config/tc-arm.c`

This chunk is the core ARM/Thumb assembler backend path for advanced instruction families and final emission. It contains many `do_*` encoder handlers for NEON, VFP, MVE, CDE, crypto, CRC, BF16, PACBTI, and related ARMv8+/M-profile instructions; then the generic assembly pipeline (`opcode_lookup`, `md_assemble`, `output_inst`); then Thumb relaxation, alignment, ELF mapping/unwind support, and large static tables for registers, PSR names, condition codes, barriers, and the `insns[]` opcode database.

Important symbols and configuration:
- `inst` is the central mutable per-instruction state: operands, condition, encoding word(s), relocations, size, relax mode, predication type, and error status.
- Feature gating is pervasive via `ARM_CPU_HAS_FEATURE`, `mark_feature_used`, and architecture/fpu extension sets like `mve_ext`, `fpu_neon_ext_armv8`, `arm_ext_v8_3`, `pacbti_ext`, `arm_ext_cde`.
- Instruction-family helpers such as `neon_check_type`, `neon_select_shape`, `neon_three_same`, `neon_two_same`, `do_vfp_nsyn_opcode`, `do_vfp_cond_or_thumb`, and `parse_operands` are heavily relied on but defined elsewhere.
- Predication state is managed through `now_pred` and the FSM helpers `it_fsm_pre_encode`, `handle_pred_state`, `it_fsm_post_encode`, `new_automatic_it_block`, and `force_automatic_it_block_close`.
- The opcode table `insns[]` is macro-generated and binds textual mnemonics to operand patterns, architecture requirements, encoding templates, and encoder callbacks.

Dependencies and integration role:
- This file sits directly between parsed assembly text and emitted object code. `opcode_lookup` resolves mnemonics plus condition/type suffixes; `md_assemble` checks architecture mode, parses operands, calls the selected encoder, records used ISA extensions, and emits bytes/relocations through `output_inst`.
- It depends on GAS fragment/fixup machinery (`fragS`, `fixS`, `frag_more`, `fix_new_exp`, `frag_var`) and BFD relocation enums for final object encoding and later linker processing.
- ELF-only paths add mapping symbols, unwind sections, and section typing (`arm_elf_change_section`, unwind helpers, `arm_init_frag`).
- Relaxation support for variable-width Thumb encodings is split across `output_relax_insn`, `md_convert_frag`, `arm_relax_frag`, and `md_pcrel_from_section`.

Notable behavior in this visible chunk:
- NEON/MVE/VFP encoders often start from generic helpers, then rewrite bits manually for special encodings like FP16 FMLA/FMLS, dot product, complex arithmetic (`vcmla`, `vcadd`), BF16 (`vdot`, `vmmla`), and MVE/CDE custom ops.
- `do_neon_mov` is a large disambiguator for many `VMOV` forms, including ARM-register/scalar/vector/VFP/immediate/systematic special cases.
- The IT/VPT FSM enforces many architecture-specific predication legality rules and also auto-synthesizes IT blocks in some Thumb modes.
- Register naming is broad: core ARM, banked, VFP/NEON, pseudo registers, iWMMXt, and newer system registers.
- `insns[]` is the authoritative static dispatch table, including old aliases, deprecated forms, and variant-specific instruction availability.

Risks and maintenance concerns:
- This code is highly stateful and bit-level; small mistakes in `inst.instruction` masking/shifting can silently misencode instructions.
- Predication legality is complex and split across opcode tags, encoder overrides, and FSM state; regressions here are easy.
- Many mnemonics share encoders across ARM/Thumb/NEON/VFP/MVE forms, so changes must preserve shape/type disambiguation.
- Relaxation logic mixes symbolic reachability, Thumb interworking, and relocation bias rules; branch/addressing bugs can appear only at link-time or on specific symbol visibilities.
- The macro-built opcode table is dense and hard to audit manually; encoder/operand mismatches are a practical review target.

Study notes:
- Best reading path in this chunk is `opcode_lookup` -> `md_assemble` -> selected `do_*` encoder -> `output_inst`.
- For conditional execution issues, focus on `enum opcode_tag` plus the IT/VPT FSM.
- For ISA coverage, use `insns[]` as the index and map each mnemonic family back to its encoder.
- For object-generation behavior, follow `fix_new_arm`, `md_convert_frag`, `arm_relax_frag`, `arm_handle_align`, and unwind table builders.

### Chunk 4: `chunk-d1fcb24147da-00004-of-00004`

## `sources/binutils-gdb/gas/config/tc-arm.c` (chunk 4/4)

- **Purpose:** This chunk is the backend “finalization and policy” half of the ARM GAS target. It applies resolved fixups into instruction encodings (`md_apply_fix`), converts unresolved fixups into BFD relocations (`tc_gen_reloc`), decides when relocations must be preserved (`arm_force_relocation`, `arm_fix_adjustable`), initializes CPU/FPU/option state (`md_begin`, `md_parse_option`), emits ELF/COFF symbol/object metadata, and computes ARM EABI attributes.

- **Important symbols and logic:**
  - `md_apply_fix` is the core relocation encoder. It handles a very wide range of ARM/Thumb/T32 relocations, including:
    - ARM immediates and ADR/ADRL synthesis (`BFD_RELOC_ARM_IMMEDIATE`, `BFD_RELOC_ARM_ADRL_IMMEDIATE`)
    - ARM/Thumb load/store offsets, coprocessor offsets, MOVW/MOVT encodings
    - ARM and Thumb branches/calls, including BL/BLX interworking rewrites
    - TLS/GOT/FDPIC relocations and special ELF-only cases
    - v8.1-M branch-family relocations (`BF13`, `BF17`, `BF19`, `LOOP12`, `BFCSEL`)
  - Helper encoders/rewriters:
    - `validate_immediate_twopart`, `validate_offset_imm`
    - `negate_data_op`, `thumb32_negate_data_op`
    - `get_thumb32_insn`, `encode_thumb2_b_bl_offset`
  - Reloc emission and policy:
    - `tc_gen_reloc` maps GAS fixups to object-format relocations and rejects internal-only fixups that should have been resolved earlier.
    - `arm_force_relocation` and `arm_fix_adjustable` preserve relocations for interworking, function symbols, GOT/TLS/group relocs, and limited-range MOVW/MOVT-style relocations.
    - `arm_apply_sym_value` allows local same-section symbol folding only for specific interworking-safe branch cases.
  - Option/config state:
    - Boolean knobs include `flag_warn_syms`, `thumb_mode`, `support_interwork`, `target_big_endian`, `arm_fdpic`, `fix_v4bx`, warning modes, and float ABI selection.
    - CPU/FPU/arch selection is table-driven via `arm_cpus`, `arm_archs`, `arm_extensions`, `arm_fpus`, `arm_opts`, `arm_legacy_opts`, and `arm_long_opts`.
    - `md_begin` builds opcode/register/condition/reloc hash tables and merges selected CPU/FPU feature sets.
  - ELF attribute generation:
    - `aeabi_set_public_attributes` derives `Tag_CPU_arch`, profile, ISA use, VFP/NEON/MVE/divide/virtualization tags from selected or autodetected feature sets.
    - `get_aeabi_cpu_arch_from_fset` and `have_ext_for_needed_feat_p` implement the architecture-to-EABI mapping logic.

- **Dependencies visible in this chunk:**
  - Heavy dependence on GAS/BFD internals: `fixS`, `fragS`, `segT`, `arelent`, `asymbol`, `bfd_reloc_code_real_type`, `bfd_set_arch_mach`, `bfd_reloc_type_lookup`.
  - ARM feature machinery and symbol metadata macros: `ARM_CPU_HAS_FEATURE`, `ARM_MERGE_FEATURE_SETS`, `THUMB_IS_FUNC`, `ARM_IS_FUNC`, `S_FORCE_RELOC`, `S_GET_SEGMENT`, `S_SET_THREAD_LOCAL`, `BSF_FUNCTION`.
  - Object-format conditionals are pervasive: `OBJ_ELF`, `OBJ_COFF`, `TE_PE`, `TE_WINCE`, `TE_VXWORKS`.
  - Byte encoding helpers (`md_chars_to_number`, `md_number_to_chars`, `put_thumb32_insn`) connect fixup logic to actual instruction bytes.

- **Integration role in the assembler:**
  - This code sits between earlier parsing/instruction selection and final object emission.
  - Parser/directive state (`.cpu`, `.arch`, `.fpu`, `.arch_extension`, CLI `-mcpu/-march/-mfpu/...`) feeds `selected_arch`, `selected_ext`, `selected_cpu`, `selected_fpu`, which are then consulted by fixup and relocation logic.
  - At output time it:
    - patches instruction bytes for resolvable fixups,
    - emits relocations for unresolved or linker-required cases,
    - annotates symbols for ARM/Thumb interworking,
    - chooses output target format and ARM EABI attributes.

- **Risks and maintenance notes:**
  - `md_apply_fix` is a large switch with many architecture- and object-format-specific paths; regressions are likely if new relocations or ISA variants are added without updating range checks, REL/RELA handling, and interworking rewrites together.
  - Interworking behavior is encoded through symbol attributes plus same-section/local-symbol heuristics; mistakes here can silently produce wrong `bl`/`blx` transformations or incorrect relocation suppression.
  - CPU/arch/extension tables are duplicated across parsing and EABI-attribute selection (`arm_cpus`, `arm_archs`, `cpu_arch_ver`, extension tables). Adding a new architecture requires coordinated updates in several places.
  - Extension parsing is intentionally strict: extensions must be alphabetically ordered, and add/remove ordering matters. That is easy to break in tests or user-facing docs.
  - REL vs RELA behavior is subtle throughout (`section->use_rela_p`, addend rewriting, limited immediate fields). Study these paths carefully before changing relocation semantics.
  - `arm_tc_equal_in_insn` is a small but useful diagnostic feature: it warns once per symbol when assignments create names matching ARM mnemonics, catching confusing source mistakes.
