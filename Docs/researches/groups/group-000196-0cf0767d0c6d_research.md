## `sources/binutils-gdb/gas/config/tc-rl78.c`
Purpose: GAS backend implementation for Renesas RL78 assembly parsing, encoding, fixup generation, ELF flag handling, and branch/link relaxation.

Important symbols/configuration:
- `rl78_bytesT` is the core per-instruction staging buffer: prefix/base/op bytes, up to 2 fixups, up to 2 relax descriptors, link-relax flags, and loop guards (`times_grown/shrank`).
- Emission helpers: `rl78_prefix`, `rl78_base{1,2,3,4}`, `rl78_op`, `rl78_field`, `rl78_relax`, `rl78_linkrelax_*`.
- CLI/ELF controls: `elf_flags`, `md_parse_option`, `rl78_isa_g10/g13/g14`, `rl78_elf_final_processing`, `rl78_float_cons`.
- Operand relocation syntax handled by `md_operand`: `%code(...)`, `%lo16(...)`, `%hi16(...)`, `%hi8(...)`.
- Relaxation pipeline: `rl78_frag_init`, `md_estimate_size_before_relax`, `rl78_relax_frag`, `md_convert_frag`, `rl78_handle_align`.

Dependencies:
- GAS core APIs (`frag_more`, `frag_variant`, `fix_new_exp`, `expression`, `float_cons`, `dwarf2_emit_insn`).
- RL78-specific ELF/BFD reloc definitions from `elf/rl78.h` and `rl78-defs.h`.
- External parser/lexer entry points `rl78_lex_init()` and `rl78_parse()` are assumed to populate `rl78_bytes`.

Integration role:
- Sits between parsed RL78 syntax and emitted ELF relocatable code.
- Encodes instructions, chooses reloc types, preserves relaxation metadata in `fragP->tc_frag_data`, and later rewrites opcode forms during relaxation.
- `tc_gen_reloc` expands abstract BFD relocs into RL78 relocation sequences, including synthetic operator relocs for `%lo/%hi` and symbol differences.

Risks:
- Many fixed-size arrays in `rl78_bytesT` assume parser-side limits; overflow protection is mostly implicit.
- Relaxation logic largely assumes one “primary” relax/fixup (`ri = 0`), so multi-relax/multi-fixup opcodes are fragile.
- `md_convert_frag` mutates reloc size/type/offset in place; incorrect `reloc_adjust` or subtype selection can desynchronize opcode bytes and reloc metadata.
- `%hi/%lo/%code` validation is partial and depends on operand width checks in multiple places (`rl78_op`, `rl78_cons_fix_new`).

Study notes:
- Follow one instruction through `rl78_parse` -> `md_assemble` -> `fix_new_exp` -> relaxation callbacks -> `tc_gen_reloc`.
- The branch relaxation model rewrites short conditionals into inverted-conditional + long `BR` sequences.
- `rl78_abs_sym` is a linker-script workaround for immediate-value relocation composition.

## `sources/binutils-gdb/gas/config/tc-rl78.h`
Purpose: Target hook configuration for wiring the RL78 backend into generic GAS behavior.

Important symbols/configuration:
- Declares target identity: `TC_RL78`, `TARGET_ARCH bfd_arch_rl78`, `TARGET_FORMAT "elf32-rl78"`, little-endian data/output.
- Hooks RL78-specific implementations into GAS:
  - `md_relax_frag rl78_relax_frag`
  - `TC_FRAG_TYPE struct rl78_bytesT *`
  - `TC_FRAG_INIT rl78_frag_init`
  - `TC_CONS_FIX_NEW rl78_cons_fix_new`
  - `HANDLE_ALIGN rl78_handle_align`
  - `elf_tc_final_processing rl78_elf_final_processing`
- Forces relocation preservation in code/debug sections with `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_LINKRELAX_FIXUP`.
- Enables relocation expansion support (`RELOC_EXPANSION_POSSIBLE`, `MAX_RELOC_EXPANSION 8`).

Dependencies:
- Expects types/functions from `tc-rl78.c` plus generic GAS concepts like `fragS`, `fixS`, `expressionS`, `segT`.

Integration role:
- Defines assembler-wide semantics for RL78: local labels, classic numeric constants, `. - foo` diff expressions, fixed DWARF advance-PC handling, and special relocation policy for linker relaxation.

Risks:
- Several behaviors hinge on global `linkrelax`; preserving relocations in code/debug sections trades object size for relaxation correctness.
- `TC_FORCE_RELOCATION_SUB_LOCAL` is hardwired to `1`, so generic folding opportunities are intentionally disabled.

Study notes:
- Read alongside `tc-rl78.c`; this header explains why same-section symbol adjustments are intentionally suppressed.

## `sources/binutils-gdb/gas/config/tc-rx.c`
Purpose: GAS backend for Renesas RX, covering parsing of RX and Renesas as100 dialect features, instruction encoding, ELF flags, GP/PID support, relocation generation, and substantial branch/immediate relaxation logic.

Important symbols/configuration:
- Global mode/config state: `target_big_endian`, `elf_flags`, `rx_use_conventional_section_names`, `rx_use_small_data_limit`, `rx_pid_mode`, `rx_num_int_regs`, `rx_cpu`.
- `rx_bytesT` is the instruction staging structure, extended beyond RL78 with `post[]`, special negative `n_base` markers, and fetch-alignment support.
- CLI options control endian, doubles, section naming, small-data, relax, PID, ABI, CPU variant, string-instruction policy.
- As100 compatibility features:
  - `rx_include` implements nonstandard `.INCLUDE` search semantics.
  - `rx_section` / `parse_rx_section` accept Renesas `.SECTION` syntax.
  - `scan_for_infix_rx_pseudo_ops` handles infix `.EQU` etc.
  - `rx_start_line` rewrites `?`, `?+`, `?-` local-label syntax.
- Relaxation/emission helpers: `rx_relax`, `rx_linkrelax_*`, `rx_base*`, `rx_op`, `rx_field`, `rx_disp3`, `rx_field5s*`, `rx_bfield`.
- Relaxation pipeline: `rx_fetchalign`, `rx_frag_init`, `rx_handle_align`, `rx_relax_frag`, `md_convert_frag`.

Dependencies:
- GAS core plus RX-specific reloc/ELF definitions from `elf/rx.h` and `rx-defs.h`.
- External lexer/parser `rx_lex_init()` / `rx_parse()` generate staged instruction data.

Integration role:
- Encodes RX instructions and pseudo-ops, preserves assembler dialect compatibility, initializes ABI helper symbols (`__gp`, `__pid_base`, `__rx_*_defined`), and expands abstract BFD relocs into RX relocation programs in `tc_gen_reloc`.
- Implements both assembler-time and linker-assisted relaxation for branches and variable-width immediates.
- `rx_handle_align` also emits optimized NOP padding in text sections.

Risks:
- Complex relax logic depends on staged metadata conventions; special-case `ri` selection for mixed disp/imm relaxation is easy to break.
- RX has split endianness semantics: instruction fields are always little-endian at opcode level (`RX_OPCODE_BIG_ENDIAN 0`), while data output obeys `target_big_endian`; multiple code paths must keep this distinction straight.
- GP-relative reloc generation lazily creates/finds `__gp`; behavior differs before/after symbol table freeze.
- `rx_include` manually edits input buffers and filesystem paths; path handling and environment lookup (`INC100`) are more exposed than ordinary GAS `.include`.

Study notes:
- The most important subsystems are: as100 compatibility layer, staged encoding in `rx_bytesT`, and `tc_gen_reloc`’s multi-reloc expansions (`RX_DIFF`, `RX_GPREL*`, `RX_NEG32`).
- `rx_fetchalign` is unusual: it creates synthetic machine-dependent frags used only to align following instructions against an 8-byte boundary.

## `sources/binutils-gdb/gas/config/tc-rx.h`
Purpose: GAS target configuration header for RX, connecting `tc-rx.c` into generic assembler infrastructure.

Important symbols/configuration:
- Declares target identity and formats:
  - `TC_RX`
  - `TARGET_ARCH bfd_arch_rx`
  - `TARGET_FORMAT` varies by Linux/non-Linux and data endianness.
- Hooks target behavior:
  - `md_relax_frag(SEG, FRAGP, STRETCH) rx_relax_frag(..., max_iterations)`
  - `TC_FRAG_INIT rx_frag_init`
  - `TC_CONS_FIX_NEW rx_cons_fix_new`
  - `HANDLE_ALIGN rx_handle_align`
  - `elf_tc_final_processing rx_elf_final_processing`
  - `md_start_line_hook rx_start_line`
- Enables special code alignment via `md_do_align`, using `frag_align_code` when fill is absent or default NOP.
- Renesas-vs-conventional section names are abstracted by `TEXT_SECTION_NAME`, `DATA_SECTION_NAME`, `BSS_SECTION_NAME`.

Dependencies:
- Requires `rx_relax_frag`’s extra `max_iterations` parameter; comment notes this reaches into `write.c`’s local relaxation budget to avoid PR 24464-style infinite iteration.

Integration role:
- Defines assembler-level policies around local labels, diff expressions, relocation forcing, alignment/NOP filling, and section naming, all of which shape the behavior of generic GAS passes.

Risks:
- The `md_relax_frag` macro depends on a nonstandard caller-local symbol `max_iterations`; it is tightly coupled to GAS internals.
- `TARGET_BYTES_BIG_ENDIAN 0` despite selectable data endianness is intentional but easy to misread when debugging emitted bytes.

Study notes:
- This header is the map for why RX behavior differs from “normal” GAS, especially alignment handling and start-of-line preprocessing.

## `sources/binutils-gdb/gas/config/tc-s12z.c`
Purpose: GAS backend for Freescale/NXP S12Z, including a hand-written instruction parser/encoder, operand lexer, limited relocation handling, and mostly stubbed relaxation support.

Important symbols/configuration:
- Command-line state: `register_prefix`, `literal_prefix_dollar_hex`, `md_parse_option`, `s12z_init_after_args`.
- Parsing helpers:
  - `s12z_strtol` adds `$`-hex support.
  - Lexers: `lex_constant`, `lex_expression`, `lex_imm`, `lex_reg_name`, `lex_opr`, `lex_offset`, `lex_15_bit_offset`.
- Emission helpers:
  - `s12z_new_insn`, `emit_reloc`, `emit_opr`, `emit_ext24`, `emit_15_bit_offset`.
- Instruction model:
  - `struct instruction { name, page, opc, parse_operands, alt_opc }`
  - Large static `opcodes[]` table dispatches mnemonics to operand parsers.
- Operand parser families cover register/inherent, OPR modes, relative branches, shifts, bit manipulation, field extract/insert, multiply/divide/modulo/MAC variants, and page-2 opcodes.
- Relocation side:
  - `emit_reloc` uses `BFD_RELOC_S12Z_OPR` or plain width relocs.
  - `md_apply_fix` supports `BFD_RELOC_{8,16,24,32}`, `BFD_RELOC_S12Z_OPR`, and `BFD_RELOC_16_PCREL`.

Dependencies:
- GAS core plus `opcode/s12z.h` for register metadata (`registers`, `S12Z_N_REGISTERS`, register enums/bitmasks, `PAGE2_PREBYTE`).
- BFD big-endian put helpers (`bfd_putb16/24/32`).

Integration role:
- Unlike parser-generated RL78/RX backends, this file does nearly all syntax handling manually in C.
- Converts mnemonics and operand forms directly into instruction bytes and attaches relocs for unresolved symbolic operands.
- Exposes target identity (`s12z_arch_format`, `s12z_arch`, `s12z_mach`) and minimal ELF finalization hook.

Risks:
- Relaxation support is largely unimplemented: `md_relax_table` empty, `s12z_relax_frag`, `md_convert_frag`, and `md_estimate_size_before_relax` are stubs. Code that comments about deferred relax decisions effectively relies on limited existing machinery.
- The parser is order-dependent: duplicate mnemonics in `opcodes[]` are tried sequentially until one parser matches. Ambiguity and error locality depend on that order.
- `name[20]` in `md_assemble` assumes opcode mnemonics fit; protected by `gas_assert`, but still a fixed limit.
- `emit_reloc` forcibly zeroes `fx_addnumber` for some third-party tool compatibility; that is ABI-relevant and non-obvious.
- Error handling uses shared global `fail_line_pointer`; parser backtracking must be correct to avoid misleading diagnostics.

Study notes:
- `lex_opr` is the most important function: it defines S12Z addressing-mode encodings and when symbolic expressions become `BFD_RELOC_S12Z_OPR`.
- Several comments mention “defer to relax,” but the visible relaxation implementation is incomplete; treat those paths carefully when studying actual assembler capabilities.
- Page-2 instruction handling uses `PAGE2_PREBYTE` plus sometimes “kludge” negative `opc` placeholders for aliases.

## `sources/binutils-gdb/gas/config/tc-s12z.h`
Purpose: Target configuration header for the S12Z backend.

Important symbols/configuration:
- Declares big-endian target bytes, target arch/mach/format through functions from `tc-s12z.c`.
- Enables Motorola-style syntax without mandatory pseudo-op dot: `NO_PSEUDO_DOT 1`.
- Hooks target-specific behavior:
  - `tc_init_after_args s12z_init_after_args`
  - `md_relax_frag` chooses generic `relax_frag` only for same-segment symbol frags, otherwise `s12z_relax_frag`
  - `TC_FORCE_RELOCATION tc_s12z_force_relocation`
  - `tc_fix_adjustable tc_s12z_fix_adjustable`
  - `elf_tc_final_processing s12z_elf_final_processing`
- Debug/addressing config: `DWARF2_ADDR_SIZE(bfd) 4`, `DWARF2_LINE_MIN_INSN_LENGTH 1`.
- Explicitly states `MD_APPLY_SYM_VALUE(FIX) 0`, meaning `md_apply_fix` sees values without implicit symbol addition.

Dependencies:
- Depends on target functions from `tc-s12z.c` and generic GAS relax/fix infrastructure.

Integration role:
- Encodes the policy that GAS generic relaxation is only appropriate for same-segment symbol cases; everything else is delegated to the S12Z backend.
- Sets listing layout and keeps pseudo-op and relocation behavior aligned with Motorola-family syntax expectations.

Risks:
- `md_parse_long_option` is mapped to `s12z_parse_long_option`, but no such function is visible in the provided C file; that linkage likely comes from elsewhere or is a missing/legacy interface point worth verifying.
- The header promises generic relax-table integration (`TC_GENERIC_RELAX_TABLE md_relax_table`), but the visible table is empty, reinforcing that relaxation support may be incomplete.

Study notes:
- Read this as the contract for how much of GAS is generic vs. delegated; for S12Z, many defaults are overridden, but actual relax support in the C file is minimal.
