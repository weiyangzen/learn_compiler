## `sources/binutils-gdb/gas/config/atof-ieee.c`
Purpose: generic GAS floating-literal backend that parses a decimal/string floating constant into target-emittable IEEE-style `LITTLENUM_TYPE` words, including half/single/double/extended/pseudo-extended forms.

Important symbols/configuration:
- Precision constants `H/B/F/D/X/P_PRECISION` and optional `X_PRECISION_PAD`/`P_PRECISION_PAD` define word counts and emission padding.
- `atof_ieee_detail` builds a temporary `FLONUM_TYPE` using the global `generic_floating_point_number`, calls `atof_generic`, then lowers via `gen_to_words`.
- `atof_ieee` maps format letters (`h/b/f/d/x/p`, plus aliases) to `(precision, exponent_bits)`.
- `gen_to_words` is the core encoder: handles zero, NaN, infinities, denormals, exponent overflow, explicit-integer-bit extended formats, and rounding.
- `ieee_md_atof` is the target-facing helper: consumes `input_line_pointer`, serializes words through `md_number_to_chars`, and applies end-word ordering plus padding.

Dependencies:
- GAS globals/APIs from `as.h`: `input_line_pointer`, `atof_generic`, `as_bad`, `as_warn`, `gas_assert`, `md_number_to_chars`.
- Character helpers from `safe-ctype.h`.
- Target hooks/macros alter ABI details: `TC_M68K`, `TC_I386`, `TC_LARGEST_EXPONENT_IS_NORMAL`, `FLT_CHARS`, `EXP_CHARS`.

Integration role:
- Shared implementation for many `tc-*.c` targets through `ieee_md_atof`; it centralizes float parsing while leaving target endianness/format admission to callers and preprocessor hooks.

Risks:
- Heavy reliance on mutable global state (`generic_floating_point_number` and static bit-reader globals) makes it non-reentrant.
- Encoding behavior varies materially by target macros, especially extended precision and NaN handling.
- Overflow/invalid cases intentionally emit sentinel bit patterns rather than halting assembly, so downstream behavior depends on diagnostics being noticed.
- Rounding/denormal paths are intricate and architecture-specific; they are the highest-regression area.

Study notes:
- The file operates on 16-bit “littlenums”, not bytes; byte order is deferred to callers.
- `next_bits`/`unget_bits` form a small bitstream reader over the normalized flonum mantissa.
- `P` format is treated here even though it is “not strictly IEEE”; target code is expected to filter unsupported types.

## `sources/binutils-gdb/gas/config/atof-vax.c`
Purpose: VAX-specific floating-literal encoder that converts GAS `FLONUM_TYPE` values into VAX `f/d/g/h` floating formats.

Important symbols/configuration:
- `atof_vax_sizeof` maps format letters to final byte sizes.
- `what_kind_of_float` resolves format letter to `(precision, exponent_bits)`.
- `atof_vax` allocates a temporary flonum buffer, calls `atof_generic`, then `flonum_gen2vax`.
- `flonum_gen2vax` is the main encoder: zero handling, sign validation, exponent rebiasing, mantissa packing, and one-bit rounding.
- `vax_md_atof` is the assembler entrypoint, consuming `input_line_pointer` and emitting chars with `md_number_to_chars`.

Dependencies:
- GAS interfaces from `as.h`: `input_line_pointer`, `atof_generic`, `md_number_to_chars`, `know`.
- Shared `FLONUM_TYPE`/`LITTLENUM_TYPE` representation and assembler expression parsing conventions.

Integration role:
- Parallel to `atof-ieee.c`, but specialized for VAX ABI layouts and reserved-operand invalid encoding. It is the target-local `md_atof` helper for VAX assemblers.

Risks:
- No NaN/Inf support beyond rejecting non-`+`/`-` signs and emitting reserved-operand code `0x8000`.
- Also uses static bit-reader globals, so it is not reentrant.
- Overflow detection is simpler than the IEEE path and may be easy to misread because it preserves `return_value` even after generating invalid output.

Study notes:
- VAX layout still uses the same “sign/exponent/high-fraction in first word” packing model, which is why much of the algorithm resembles the IEEE backend.
- `MAX_PRECISION` is larger here because `h` format is 16 bytes / 8 littlenums.

## `sources/binutils-gdb/gas/config/bfin-aux.h`
Purpose: declaration hub for Blackfin instruction-construction helpers used by the parser/code generator.

Important symbols/configuration:
- `REG_T` aliases `Register *` to keep prototypes compact.
- Large family of `bfin_gen_*` functions cover major ISA groups: DSP MAC/mult/ALU/shift, loads/stores, compare/logical/move, branches/calls, loops, stack ops, debug pseudo-ops, and multi-instruction bundling.
- `bfin_resource_conflict` and `bfin_gen_multi_instr` suggest packetization/resource checking for combined instructions.

Dependencies:
- Includes `bfin-defs.h` for `INSTR_T`, `Register`, `Expr_Node`, and related types.

Integration role:
- This header is the interface boundary between Blackfin parsing/semantic analysis and machine-code construction. Parser actions can stay declarative while emitters encapsulate encoding details.

Risks:
- Prototypes are highly positional and mostly untyped integers, so call-site mistakes are easy and hard to audit without matching definitions.
- ABI stability matters: parser-generated calls depend on parameter ordering rather than named structs.

Study notes:
- Useful as a map of instruction families supported by the Blackfin GAS port.
- To understand emitted encodings, pair each prototype with its implementation and the yacc/flex grammar actions that call it.

## `sources/binutils-gdb/gas/config/bfin-defs.h`
Purpose: central Blackfin assembler type/config header defining register encoding taxonomy, expression trees, instruction list structures, and parser-facing utilities.

Important symbols/configuration:
- Register-group encoding scheme: `T_REG_*`, `T_NOGROUP`, `F_REG_HIGH/LOW`, `machine_registers`.
- Classification macros such as `IS_DREG`, `IS_PREG`, `IS_SYSREG`, `IS_DAGREG`, `REG_EQUAL`.
- Immediate/form taxonomy in `const_forms_t`.
- IR/data structures:
  - `struct bfin_insn` for encoded instruction fragments plus relocation metadata.
  - `Expr_Node` tree with node/operator enums for relocatable and computed expressions.
  - `Register`, `Macfunc`, `Opt_mode`.
- Emission/relocation APIs: `gencode`, `conscode`, `conctcode`, `note_reloc*`, `Expr_Node_Gen_Reloc`.
- Parser diagnostics/state: `parse_state`, `semantic_error*`, `set_start_state`, `insn_regmask`.

Dependencies:
- Includes `opcode/bfin.h` for opcode-layer definitions.
- Uses GAS core types like `symbolS`.

Integration role:
- This is the schema for the entire Blackfin frontend: lexer/parser, semantic checks, relocation generation, and encoder all share these enums and structs.

Risks:
- Many semantics are encoded as raw numeric constants and bit patterns; changes must preserve consistency across lexer/parser/encoder.
- Register grouping and pseudo-register distinctions are macro-heavy and can hide subtle bugs in comparisons.
- Header guard name `BFIN_PARSE_H` does not match filename, so cross-file inclusion assumptions should be checked carefully.

Study notes:
- `regno` packs both class and code; many helpers depend on that packed representation.
- `Expr_Node_Reloc` vs `Expr_Node_GOT_Reloc` indicates relocation flavor is represented in the parse tree, not only in fixups.

## `sources/binutils-gdb/gas/config/bfin-lex-wrapper.c`
Purpose: wrapper compilation unit ensuring `as.h` is included before the generated Blackfin flex scanner source.

Important symbols/configuration:
- Includes `as.h` first, then directly includes `config/bfin-lex.c`.

Dependencies:
- Relies on the generated scanner file `config/bfin-lex.c`.
- The comment indicates ordering matters because `config.h` settings must be active before `stdio.h` and other headers pulled by flex output.

Integration role:
- Build glue only; it avoids header-order/configuration problems without modifying generated flex output.

Risks:
- Direct inclusion of generated C means build correctness depends on that generated file existing and matching expected interfaces.
- If flex output changes include behavior, this wrapper may need adjustment.

Study notes:
- This pattern is common in older GNU build trees where generated lexers are compiled via thin wrappers for include-order control.

## `sources/binutils-gdb/gas/config/e-crisaout.c`
Purpose: tiny emulation-definition unit instantiating a CRIS a.out GAS target via macro-driven inclusion.

Important symbols/configuration:
- `emul_format` -> `&aout_format_ops`
- `emul_name` -> `"crisaout"`
- `emul_struct_name` -> `crisaout`
- `emul_default_endian` -> `0`
- Includes `emul-target.h`, which likely materializes the actual emulation object/functions from these macros.

Dependencies:
- `as.h`, `emul.h`, and the code-generation template in `emul-target.h`.

Integration role:
- Registers one assembler emulation variant for CRIS using a.out object format.

Risks:
- Almost all behavior is hidden in `emul-target.h`; correctness depends on macro values being exact.
- `emul_default_endian` is numeric and opaque here, so meaning must be confirmed from shared emulation code.

Study notes:
- Best read alongside sibling `e-*.c` files and `emul-target.h` to understand the generated interface.

## `sources/binutils-gdb/gas/config/e-criself.c`
Purpose: macro-instantiated CRIS ELF emulation definition.

Important symbols/configuration:
- Same pattern as `e-crisaout.c`, but `emul_format` is `&elf_format_ops` and `emul_name` is `"criself"`.

Dependencies:
- `as.h`, `emul.h`, `emul-target.h`.

Integration role:
- Supplies the ELF-formatted CRIS assembler emulation variant.

Risks:
- Same template-driven opacity as the a.out variant; differences are entirely in macro parameters.

Study notes:
- This file shows the emulation layer cleanly separates object format selection from target ISA parsing logic.

## `sources/binutils-gdb/gas/config/e-mipself.c`
Purpose: macro-instantiated MIPS ELF emulation definitions for big-endian, little-endian, and default-endian modes in one translation unit.

Important symbols/configuration:
- Reuses `emul-target.h` three times with different macro sets:
  - `"mipsbelf"` / `mipsbelf` / `emul_default_endian 1`
  - `"mipslelf"` / `mipslelf` / `emul_default_endian 0`
  - `"mipself"` / `mipself` / `emul_default_endian 2`
- Uses `&elf_format_ops` throughout.

Dependencies:
- `as.h`, `emul.h`, `emul-target.h`.

Integration role:
- Generates multiple MIPS ELF emulation descriptors without duplicating template code, likely enabling assembler selection by configured emulation name.

Risks:
- Multiple include-pass macro generation is concise but brittle; incorrect `#undef` hygiene would silently cross-contaminate definitions.
- Endian mode values are magic constants here and require template/shared-code context to interpret.

Study notes:
- This is a good example of GNU binutils’ macro-template style for target matrix expansion.

## `sources/binutils-gdb/gas/config/itbl-mips.h`
Purpose: target-adaptation header connecting generic instruction-table (“itbl”) code to MIPS coprocessor opcode structures.

Important symbols/configuration:
- Processor-space constants: `NUMBER_OF_PROCESSORS 4`, `MAX_BITPOS 31`.
- COP encoding/decoding macros:
  - `MIPS_ENCODE_COP_NUM`
  - `MIPS_IS_COP_INSN`
  - `MIPS_DECODE_COP_NUM`
  - `MIPS_DECODE_COP_COFUN`
- Generic itbl bridge macros:
  - `ITBL_IS_INSN`, `ITBL_DECODE_PNUM`, `ITBL_ENCODE_PNUM`
  - `ITBL_OPCODE_STRUCT`, `ITBL_OPCODES`, `ITBL_NUM_OPCODES`, `ITBL_NUM_MACROS`

Dependencies:
- `opcode/mips.h` for `mips_opcode`, `mips_opcodes`, `NUMOPCODES`, `M_NUM_MACROS`.

Integration role:
- Lets shared coprocessor-table support code operate on MIPS by supplying ISA-specific encoding rules and opcode-table bindings.

Risks:
- Macro arithmetic on raw opcode fields is compact but easy to misuse; bit-position assumptions are fixed to MIPS encoding.
- Header exposes no type safety; all integration is preprocessor-driven.

Study notes:
- `MIPS_OPCODE_COP0` encodes the COPz+CO major opcode pattern, and the generic layer appears to treat coprocessor number as a pluggable “processor number”.

## `sources/binutils-gdb/gas/config/kvx-parse.c`
Purpose: KVX assembler parser driver implementing tokenization, instruction-prefix trie lookup, token-class assignment/promotion, recursive-descent parsing over precomputed grammar rules, and diagnostic reporting.

Important symbols/configuration:
- Relocation/pseudo-function helpers:
  - `has_relocation_of_size` filters immediate classes based on relocation semantics and `env.params.arch_size`.
  - `kvx_get_pseudo_func2` matches symbol pseudo-functions against allowed reloc variants and available modes.
- Trie implementation for instruction names:
  - `node_s`/`node_list_s`, `insert`, `longest_match`, `free_node`.
- Tokenization/classification:
  - `read_token`, `get_token_class`, `is_insn`, `promote_token`.
  - Immediate parsing uses GAS `expression()` and distinguishes concrete constants, `O_symbol`, and `O_pseudo_fixup`.
- Parser:
  - `parse_with_restarts` walks `env.rules` using `steering_rule` entries, supports epsilon rules, limited backtracking, and token “promotion”.
  - `assign_final_values` postprocesses modifier values.
  - `parse` drives the full parse and emits `as_bad` diagnostics, optionally richer when `env.opts.diagnostics` is enabled.
- Lifecycle:
  - `setup` selects ISA tables by ELF core id (`ELF_KVX_CORE_KV3_1`, `KV3_2`, `KV4_1`) and builds the instruction trie.
  - `cleanup` frees trie storage.

Dependencies:
- GAS core: `as.h`, `expression`, `input_line_pointer`, `as_bad`, `str_hash_find`.
- KVX-specific environment from `kvx-parse.h`, including global `env`, token classes, rules, reloc hash, pseudo-function tables, modifier tables, and setup routines.
- ELF architecture ids from `<elf/kvx_elfids.h>`.

Integration role:
- This is the front-end parser core for KVX GAS. It sits between raw source text and later operand insertion/encoding, using grammar tables and token metadata prepared elsewhere.

Risks:
- Many parser decisions depend on global mutable `env`, so behavior is configuration-sensitive and not reentrant.
- The recursive parser/backtracking flow is subtle; failure recovery uses farthest-error heuristics rather than a formal parse forest.
- Token promotion logic for immediates/register classes is dense and entwined with relocation legality, making regressions likely when adding new operand classes.
- The file itself flags part of the trie representation as “This is bad!”, suggesting known technical debt.

Study notes:
- Instruction tokenization is optimized by trie longest-prefix matching, avoiding naive scan of all mnemonics.
- `promote_token` and `get_token_class` are central to understanding how one lexical token can satisfy broader/narrower grammar classes.
- `assign_final_values` shows parsing uses pseudo-classes first, then normalizes values for actual encoding later in `tc-kvx.c`.
