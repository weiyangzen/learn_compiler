## `sources/binutils-gdb/gas/config/tc-visium.h`

- Purpose: GAS target configuration header for VISIUM. It binds the generic assembler core to `tc-visium.c` hooks and declares target-wide ABI/format assumptions.
- Important symbols/config:
  - `TC_VISIUM`, `TARGET_ARCH bfd_arch_visium`, `TARGET_FORMAT "elf32-visium"`, `TARGET_BYTES_BIG_ENDIAN 1`.
  - Enables local numeric labels (`LOCAL_LABELS_FB`), PC-relative diff expressions (`DIFF_EXPR_OK`), normal `.word` handling (`WORKING_DOT_WORD`), and CFI support (`TARGET_USE_CFIPOP 1`).
  - DWARF defaults are target-specific: min insn length `4`, return column `21`, CIE data alignment `-4`.
- Hooks into GAS:
  - Fixup control via `tc_fix_adjustable(FIXP) -> visium_fix_adjustable`.
  - Alignment and relaxation via `visium_handle_align`, `visium_relax_frag`.
  - PC-relative base via `MD_PCREL_FROM_SECTION -> visium_pcrel_from_section`.
  - Frame/debug helpers via `visium_cfi_frame_initial_instructions` and `visium_regname_to_dw2regnum`.
- Dependencies/integration role: depends on GAS core structs like `fix`, `frag`, `asection`, `segT`, plus BFD arch/format constants. This file is purely declarative glue; real semantics live in `tc-visium.c`.
- Risks:
  - Hard-coded endianness, ELF format, and DWARF register/stack conventions must match backend and toolchain ABI exactly.
  - `MAX_MEM_FOR_RS_ALIGN_CODE` is fixed-size and assumes specific worst-case alignment sequence sizing.
- Study notes: read this as the contract surface for the VISIUM backend; every macro here tells GAS which machine-dependent callbacks exist and which generic behaviors are overridden.

## `sources/binutils-gdb/gas/config/tc-wasm32.c`

- Purpose: machine-dependent assembler implementation for wasm32, including opcode lookup, operand parsing, LEB128/immediate encoding, relocation generation, and minimal backend option handling.
- Important symbols/config:
  - `enum wasm_class` groups instructions by operand behavior instead of per-opcode parsing logic.
  - `wasm32_opcodes[]` is populated from `opcode/wasm.h` through `WASM_OPCODE(...)`; the table drives mnemonic lookup and class dispatch.
  - Global syntax settings: comments `";#"`, no line separator chars, no machine pseudo-ops beyond the empty table.
- Core assembly flow:
  - `md_begin` builds `wasm32_hash` from opcode names and sets GAS flags: no link relaxation, section-name substitution enabled, comments allowed, locals kept.
  - `md_assemble` extracts mnemonic, finds the first matching opcode, emits DWARF line info, then delegates operand parsing to `wasm32_operands`.
  - `wasm32_operands` emits the opcode byte and encodes immediates according to class: block types, load/store alignment+offset, locals, branch depths, calls, constants, `br_table`, and synthetic `signature`.
- Encoding and relocations:
  - Integer immediates use `wasm32_put_{u,s}leb128`; symbolic expressions are turned into padded placeholder bytes plus relocations via `wasm32_leb128`.
  - Special relocation syntaxes are recognized inline: `@gotcode`, `@got`, `@plt{...}`. `@plt{sig}` also emits a second relocation `R_WASM32_PLT_SIG` against a synthetic signature symbol.
  - `md_apply_fix` only fully resolves non-symbolic, non-PC-relative values in place; plain PC-relative `BFD_RELOC_32` is converted to `BFD_RELOC_32_PCREL`.
  - `tc_gen_reloc` turns `fixS` into ELF relocations using BFD lookup.
- Dependencies/integration role:
  - Uses GAS parser/expression machinery (`expression`, `input_line_pointer`, `float_cons`, `frag` append macros, `reloc_list`).
  - Depends on ELF wasm relocation names from `elf/wasm32.h` and opcode metadata from `opcode/wasm.h`.
  - Integrates with DWARF via `dwarf2_emit_insn`.
- Risks:
  - `str_hash_insert` stores one opcode per name; if `opcode/wasm.h` contains duplicate mnemonics whose encoding differs by signature/class, lookup relies on the “first inserted” entry and this file does not disambiguate further.
  - `wasm32_signature` assumes a narrow `F[ilfd]*v?E`-style syntax and reports errors late while already consuming input.
  - `wasm32_put_long_uleb128(bits, 0)` pads relocation placeholders to a fixed encoded width; backend/linker must agree with this non-minimal form.
  - `strndup`-allocated signature strings are passed to `symbol_find_or_make`; ownership expectations are not visible here.
- Study notes:
  - This backend is intentionally simple: no relaxation, almost all complexity is in operand-class parsing and relocation synthesis.
  - The synthetic `"signature"` pseudo-instruction is notable: it is modeled as an opcode class even though the comment says it is not an opcode.

## `sources/binutils-gdb/gas/config/tc-wasm32.h`

- Purpose: target configuration header for wasm32, defining ABI/format constants and wiring GAS into the wasm32 backend functions.
- Important symbols/config:
  - `TC_WASM32`, `TARGET_FORMAT "elf32-wasm32"`, `TARGET_ARCH bfd_arch_wasm32`, `TARGET_MACH 1`.
  - Little-endian encoding is enforced via `TARGET_BYTES_BIG_ENDIAN 0` and `md_number_to_chars number_to_chars_littleendian`.
  - Relocation policy is aggressive: `EXTERN_FORCE_RELOC 1`, `TC_FORCE_RELOCATION*` variants all route through `wasm32_force_relocation`, and even local/subtraction forms are forced.
  - PC-relative base is fixed to zero with `MD_PCREL_FROM_SECTION(FIX, SEC) 0`, matching relocation-offset-relative semantics noted in the comment.
  - DWARF assumes 32-bit addresses, min insn length `1`, data alignment `-1`, return column `36`, and enabled CFI.
  - WebAssembly block type byte constants are defined here (`BLOCK_TYPE_*`).
- Dependencies/integration role:
  - Pairs with `tc-wasm32.c` by declaring `wasm32_force_relocation` and `wasm32_fix_adjustable`.
  - Establishes ELF/fixup behavior that the GAS core uses before it reaches backend C code.
- Risks:
  - Forcing relocations broadly means more expressions survive to the linker; that is correct for wasm object semantics, but increases dependence on downstream relocation support.
  - `DWARF2_DEFAULT_RETURN_COLUMN 36` is explicitly marked ABI-dependent; mismatch would produce incorrect unwind/debug info.
- Study notes: this header shows wasm32 is treated as a reloc-heavy ELF target with almost no assembler-time relaxation or symbol folding.

## `sources/binutils-gdb/gas/config/tc-xgate.c`

- Purpose: assembler backend for Freescale XGATE. It parses mnemonics/operands, selects an opcode variant by operand shape, expands macro instructions, emits machine words, and handles XGATE-specific relocations/ELF flags.
- Important symbols/config:
  - Target state includes opcode hash `xgate_hash`, selected architecture variant `current_architecture`, ABI flags `elf_flags`, and several assembly-time flags (`fixup_required`, `autoHiLo`, syntax/printing flags).
  - Operand model:
    - `register_id` covers `r0`-`r7`, `pc`, `ccr`.
    - `op_modifiers` covers post-increment, pre-decrement, `%hi`, `%lo`.
    - `s_operand` carries parsed expression, register, and modifier.
  - Command-line options:
    - `-m v1|v2|v3` selects architecture.
    - `--mshort/--mlong` and `--mshort-double/--mlong-double` toggle ELF ABI flags.
    - Debugging helpers print syntax/opcodes or generate examples.
- Core assembly flow:
  - `md_begin` copies and sorts `xgate_opcodes`, groups identical mnemonic names into `xgate_opcode_handle`, and hashes handles by mnemonic.
  - `md_assemble` extracts the mnemonic, parses up to three operands, picks a matching opcode form via `xgate_find_match`, then either assembles one instruction or expands a macro opcode into multiple real instructions.
  - `xgate_scan_operands` allocates output bytes, computes available operand bit positions from the opcode format, parses operands against constraint characters, inserts operand bits, and writes final instruction bytes.
- Parsing and matching:
  - `xgate_get_operands` recognizes optional `#`, modifiers, registers, and expressions.
  - `xgate_find_match` is heavily constraint-driven, mapping operand count/register kinds to strings like `XGATE_OP_DYA`, `XGATE_OP_IMM16`, `XGATE_OP_IDR`, etc. from `opcode/xgate.h`.
  - `xgate_parse_operand` interprets constraint characters:
    - `r`, `+`, `c`, `p` for registers/forms.
    - `iN` for immediates with constant folding or relocation creation.
    - `b9` / `ba` for PC-relative branches.
- Relocations and fixups:
  - `md_apply_fix` knows many XGATE-specific relocation encodings: 9/10-bit PC-relative branches, hi/lo immediates, 3/4/5-bit immediates, plus generic 8/16/32-bit writes.
  - `tc_gen_reloc` defaults zero relocation type to `BFD_RELOC_16`, and special-cases `BFD_RELOC_VTABLE_ENTRY` by storing the vtable index in `reloc->address`.
  - `tc_xgate_force_relocation` preserves `BFD_RELOC_XGATE_RL_GROUP`; `tc_xgate_fix_adjustable` keeps several relocations symbol-based for linker relaxation/vtable correctness.
  - `xgate_frob_symbol` marks ELF symbols as XGATE-owned via `st_target_internal = 1`.
  - `xgate_elf_final_processing` writes final ELF ABI/machine flags.
- Dependencies/integration role:
  - Depends on `opcode/xgate.h` for opcode tables/constraint strings and `elf/xgate.h` for ABI/reloc flags.
  - Uses standard GAS/BFD services for expression parsing, fixup creation, frag emission, relocation lookup, and DWARF instruction markers.
- Risks:
  - `MAX_OPCODES 0x05` caps number of opcode variants per mnemonic; if the opcode table grows beyond that for one mnemonic, storage would overflow silently.
  - Macro expansion relies on semicolon-separated sub-opcodes embedded in `constraints`; this is compact but brittle and hard to validate.
  - Endianness handling is subtle: some paths use `bfd_putl16`, others `number_to_chars_bigendian`/`bfd_putb16`; correctness depends on instruction format expectations.
  - `md_convert_frag` is unimplemented and aborts; any future machine-dependent frag conversion path would currently fail.
- Study notes:
  - This backend is custom parser/encoder code, not CGEN-driven.
  - The opcode “constraint language” is the real specification surface; understanding `opcode/xgate.h` is essential to follow assembly semantics.

## `sources/binutils-gdb/gas/config/tc-xgate.h`

- Purpose: GAS target header for XGATE, exposing architecture/format hooks and policy macros to the generic assembler.
- Important symbols/config:
  - `TC_XGATE`, `TC_M68K` (for MRI mode reuse), `TARGET_BYTES_BIG_ENDIAN 1`, `NO_PSEUDO_DOT 1`.
  - Target identity comes from functions: `TARGET_ARCH (xgate_arch())`, `TARGET_MACH (xgate_mach())`, `TARGET_FORMAT (xgate_arch_format())`.
  - Listing formatting is customized via `LISTING_*` macros and `xgate_listing_header()`.
  - Uses generic relax table via `TC_GENERIC_RELAX_TABLE md_relax_table`.
  - `TC_HANDLES_FX_DONE`, `DIFF_EXPR_OK`, and `MD_APPLY_SYM_VALUE 0` signal custom fixup handling.
  - Hooks: `TC_FORCE_RELOCATION -> tc_xgate_force_relocation`, `tc_fix_adjustable -> tc_xgate_fix_adjustable`, `elf_tc_final_processing -> xgate_elf_final_processing`, `tc_frob_symbol -> xgate_frob_symbol`.
- Dependencies/integration role:
  - Connects GAS core control flow to the C backend in `tc-xgate.c`.
  - Depends on backend functions to determine target format dynamically instead of using fixed constants.
- Risks:
  - Header comments mention relaxation support that is still disabled/unfinished; configuration and implementation are not fully aligned.
  - `LISTING_WORD_SIZE 1` with comments saying “word” can be confusing on a 16-bit instruction set.
- Study notes: compared with simpler headers, this one delegates more to runtime functions because XGATE target/ABI details are selected from options rather than hard-coded.

## `sources/binutils-gdb/gas/config/tc-xstormy16.c`

- Purpose: assembler backend for Sanyo XSTORMY16 built on CGEN. It initializes the CGEN CPU description, delegates instruction parsing/encoding to CGEN, and adds target-specific fixup/relocation behavior, especially `@fptr(...)`.
- Important symbols/config:
  - `xstormy16_insn` bundles CGEN instruction, fields, encoded buffer, fixups, and operand indices for one instruction.
  - `md_pseudo_table` overrides `.word` to `cons` with size `4`, which is target-visible behavior.
  - `O_fptr_symbol` extends the expression operator space for function-pointer syntax handling.
  - `skipping_fptr` is a parser-state flag used to suppress `@fptr` tagging in differences like `@fptr(foo) - @fptr(bar)`.
- Core assembly flow:
  - `md_begin` opens the CGEN CPU descriptor with little-endian mode, initializes assembler tables, and registers `gas_cgen_parse_operand`.
  - `md_assemble` resets parser state, initializes GAS CGEN parsing, asks `xstormy16_cgen_assemble_insn` to parse/encode, then finalizes with `gas_cgen_finish_insn`.
- `@fptr` handling:
  - `md_operand` recognizes `@fptr(expr)`, validates syntax, parses the nested expression, and converts symbolic expressions into `O_fptr_symbol` unless it detects subtraction of two fptr expressions.
  - `xstormy16_cons_fix_new` maps `O_fptr_symbol` to `BFD_RELOC_XSTORMY16_FPTR16` for 2-byte data fixups, but degrades 4-byte cases to plain `BFD_RELOC_32` for debug data.
  - `xstormy16_cgen_record_fixup_exp` does the same for instruction operands, restricting support to `XSTORMY16_OPERAND_IMM16` and shifting `fx_where` by 2.
- Relocations/fixups:
  - `md_pcrel_from_section` leaves cross-section/forced relocations for the linker, otherwise uses frag address plus fixup offset.
  - `md_cgen_lookup_reloc` maps CGEN operand kinds to BFD relocation codes and adjusts `fx_where` / `fx_addnumber` for packed or PC-relative fields.
  - `xstormy16_force_relocation` forces out `BFD_RELOC_XSTORMY16_FPTR16`; `xstormy16_fix_adjustable` keeps vtable and fptr relocs symbol-based.
  - `xstormy16_md_apply_fix` is a customized copy of generic CGEN fixup application:
    - upgrades generic relocations to PC-relative forms when needed,
    - resolves CGEN operand reloc placeholders (`fx_r_type >= BFD_RELOC_UNUSED`),
    - directly inserts resolved values into instruction fields,
    - zeroes unresolved in-place values because this is treated as a RELA port,
    - accumulates final addends in `fx_addnumber`.
- Dependencies/integration role:
  - Strongly depends on CGEN (`cgen.h`, `xstormy16-desc.h`, `xstormy16-opc.h`) for instruction definitions and operand insertion logic.
  - Uses GAS core fixup and data emission paths for both instruction and data relocations.
- Risks:
  - `xstormy16_md_apply_fix` is a fork of generic CGEN logic; divergence from upstream helper behavior is a maintenance risk.
  - `fx_where += 2` adjustments appear in multiple relocation paths; incorrect offset assumptions would corrupt packed instruction relocations.
  - No assembler relaxation is supported; both `md_estimate_size_before_relax` and `md_convert_frag` abort.
- Study notes:
  - This backend is mostly “CGEN plus target exceptions.” The exceptions are the important part: `@fptr`, packed-field relocation offsets, and RELA-style fixup handling.
  - The special handling for `@fptr(foo) - @fptr(bar)` is easy to miss but important for generated computed-goto style code.

## `sources/binutils-gdb/gas/config/tc-xstormy16.h`

- Purpose: target configuration header for XSTORMY16, binding GAS to the CGEN-based backend and defining object/debug/fixup policies.
- Important symbols/config:
  - `TC_XSTORMY16`, fixed target identity `bfd_arch_xstormy16`, `"elf32-xstormy16"`, little-endian (`TARGET_BYTES_BIG_ENDIAN 0`).
  - Enables local labels and diff expressions (`LOCAL_LABELS_FB`, `DIFF_EXPR_OK`), normal `.word` handling, and states `MD_APPLY_SYM_VALUE 0`.
  - Redirects core hooks:
    - `md_apply_fix -> xstormy16_md_apply_fix`
    - `tc_fix_adjustable -> xstormy16_fix_adjustable`
    - `TC_FORCE_RELOCATION -> xstormy16_force_relocation`
    - `tc_gen_reloc -> gas_cgen_tc_gen_reloc`
    - `MD_PCREL_FROM_SECTION -> md_pcrel_from_section`
    - `TC_CONS_FIX_NEW -> xstormy16_cons_fix_new`
    - `md_cgen_record_fixup_exp -> xstormy16_cgen_record_fixup_exp`
  - DWARF min instruction length is `2`.
  - `TC_FX_SIZE_SLACK(FIX) 2` documents that this target over-allocates fixup size.
- Dependencies/integration role:
  - This header is the bridge between GAS generic code and the CGEN/custom routines in `tc-xstormy16.c`.
  - It explicitly opts into `TC_HANDLES_FX_DONE`, so the backend owns more of the fixup lifecycle.
- Risks:
  - `TC_FX_SIZE_SLACK` is a visible workaround for backend sizing issues; it suggests historical fragility in encoded-fixup sizing.
  - Because reloc generation is delegated to generic CGEN code while fix application is overridden, correctness depends on those two paths staying consistent.
- Study notes: read this file alongside `tc-xstormy16.c` to see where the target uses generic CGEN behavior unchanged and where it substitutes custom hooks.
