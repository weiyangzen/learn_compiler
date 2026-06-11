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
