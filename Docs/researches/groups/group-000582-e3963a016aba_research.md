## `sources/binutils-gdb/opcodes/v850-opc.c`
- Purpose: central V850 opcode/operand definition file for libopcodes; it encodes operand bit layouts, validation/packing helpers, and the large `v850_opcodes[]` instruction table used by assembler/disassembler paths.
- Important symbols: `OP/BOP/BOP7/one/two` build opcode words; many `insert_*`/`extract_*` helpers implement split-field immediates, displacements, register encodings, bitfield operands, vectors, cache/prefetch ops, and SR/SelID packing; `v850_msg_is_out_of_range` classifies selected diagnostics; `v850_operands[]` maps operand IDs to width/shift/handlers/flags/relocs.
- Dependencies/config: tightly coupled to `opcode/v850.h` flag definitions, BFD relocation constants, and `gas/config/tc-v850.c` per comments; operand table order matters for assembler relaxation and alias handling, especially `D9_RELAX` immediately before `D22`.
- Integration role, risks, study notes: `v850_opcodes[]` is both disassembler match data and assembler overload-resolution data, so table order is ABI-like behavior; `G_pos` makes `POS`/`WIDTH` stateful and order-dependent; many helpers depend on alignment/sign-extension corner cases, and pointer-identity checks in `v850_msg_is_out_of_range` mean error strings must stay canonical.

## `sources/binutils-gdb/opcodes/vax-dis.c`
- Purpose: VAX single-instruction disassembler that fetches variable-length instructions, decodes addressing modes, and prints operands/instruction mnemonics.
- Important symbols: `reg_names`, `entry_mask_bit`, `NEXTBYTE/NEXTWORD/NEXTLONG`, `struct private`, `FETCH_DATA`, `fetch_data`, `print_insn_mode`, `print_insn_arg`, and `print_insn_vax`; `parse_disassembler_options` supports `-M entry:...` hints for ROM-like disassembly.
- Dependencies/config: uses `opcode/vax.h` opcode table `votstrs`, `disassemble_info` callbacks, BFD symbol flags (`BSF_FUNCTION`, `BSF_SYNTHETIC`), and longjmp-based bailout on memory faults.
- Integration role, risks, study notes: symbol-aware special cases treat function-entry words and PLT tails as data rather than instructions; operand decoding is recursive for index mode and guarded against invalid nested forms; state for parsed options and forced entry addresses is process-global and intentionally leaks memory because teardown hooks are absent.

## `sources/binutils-gdb/opcodes/visium-dis.c`
- Purpose: Visium disassembler for fixed 32-bit instructions, split by major instruction class with parity checking before decode.
- Important symbols: `struct private`, `FETCH_DATA/fetch_data`, `size_names`, `cc_names`, and `disassem_class0` through `disassem_class3`; `print_insn_visium` computes byte parity, class-selects on `(ins >> 25) & 0x3`, and prints `err` on illegal encodings.
- Dependencies/config: relies on masks/opcode constants from `opcode/visium.h`, `disassemble_info` callbacks, and `setjmp`/`longjmp` for fetch failures.
- Integration role, risks, study notes: decoder is handwritten and validation-heavy, rejecting illegal combinations of condition-code bits, EAM/FP selectors, size fields, and unused bits; branch metadata in `disassemble_info` is mostly defaulted and not richly populated; parity failure short-circuits all decode, so parity is part of architectural validity here.

## `sources/binutils-gdb/opcodes/visium-opc.c`
- Purpose: thin translation unit that only includes `ansidecl.h` and `opcode/visium.h`.
- Important symbols/config: none defined locally; this likely exists to provide a build anchor for declarations/macros coming from the header.
- Dependencies: entirely dependent on `opcode/visium.h` for opcode data or inline definitions.
- Integration role, risks, study notes: no executable logic is visible here; if behavior changes, the real source is almost certainly in the included header or elsewhere.

## `sources/binutils-gdb/opcodes/wasm32-dis.c`
- Purpose: WebAssembly disassembler that maps 1-byte opcodes to semantic classes and decodes trailing immediates such as LEB128 integers, block types, loads/stores, calls, locals, and floating constants.
- Important symbols: `enum wasm_class`, `struct wasm32_private_data`, `wasm32_opcodes[]` via `opcode/wasm.h`, `disassemble_init_wasm32`, `wasm_read_leb128`, `read_f32`, `read_f64`, and `print_insn_wasm32`; supported `-M` options are `registers` and `globals`.
- Dependencies/config: uses `disassemble_info`, BFD/ELF symbol structures, `floatformat` helpers, `safe-ctype`, and WebAssembly ELF section naming conventions through `section_prefix`.
- Integration role, risks, study notes: disassembler state is installed in `info->private_data`, but initialization uses a `static struct wasm32_private_data`, so option state is shared across users of the process; call targets are symbol-filtered by temporary `section_prefix`; LEB128 overflow/incomplete-number handling is explicit and conservative, and invalid block type values or truncated immediates hard-fail with `-1`.

## `sources/binutils-gdb/opcodes/xgate-dis.c`
- Purpose: XGATE disassembler that lazily builds a decode table from the opcode metadata, matches 16-bit opcodes, and prints operands according to shorthand constraint strings.
- Important symbols: `struct decodeInfo`, globals `decodeTable`, `initialized`, `previousOpName`, `perviousBin`, plus `print_insn`, `ripBits`, `macro_search`, and `find_match`; operand formats are keyed by strings like `XGATE_OP_TRI`, `XGATE_OP_REL9`, `XGATE_OP_IMM8`.
- Dependencies/config: driven by `xgate_opcodes` / `xgate_num_opcodes` from `opcode/xgate.h`, plus `libiberty` allocation and `disassemble_info` memory/address printers.
- Integration role, risks, study notes: initialization derives masks by parsing opcode format strings and asserts consistency against `bin_opcode`; alias/macro entries are filtered by `cycles_min != 0`; global previous-instruction state is used to reconstruct macro-style 16-bit immediates, which makes output context-sensitive and non-reentrant.

## `sources/binutils-gdb/opcodes/xgate-opc.c`
- Purpose: static opcode/metadata table for Freescale XGATE, including encoding strings, cycle counts, CCR effects, CPU variants, aliases, and macro pseudo-ops.
- Important symbols: many CCR flag macros (`CHG_*`, `CLR_*`, `SET_*`), operand-mode aliases (`OP_TRI`, `OP_REL9`, `OP_mADD`, etc.), `ALL`, and the exported `xgate_opcodes[]` / `xgate_num_opcodes`.
- Dependencies/config: relies on `opcode/xgate.h` for operand-mode strings, flag bits, CPU masks, and `struct xgate_opcode`; format strings like `"00011rrrrrrrrr11"` are consumed by the disassembler’s table builder.
- Integration role, risks, study notes: entries with zero cycle counts are used as macro/alias metadata rather than real machine instructions; comments show this table mixes semantic metadata with decode data, so consumers must understand both; correctness depends on format-string, `bin_opcode`, and constraint-string consistency.

## `sources/binutils-gdb/opcodes/xstormy16-asm.c`
- Purpose: CGEN-generated assembler front-end for xstormy16, with local custom operand parsers layered on top of generic CGEN parse/insert machinery.
- Important symbols: custom helpers `parse_mem8`, `parse_small_immediate`, `parse_immediate16`; main operand dispatcher `xstormy16_cgen_parse_operand`; regex builder `xstormy16_cgen_build_insn_regex`; generic matcher `parse_insn_normal`; top-level assembler entry `xstormy16_cgen_assemble_insn`.
- Dependencies/config: built on CGEN APIs from `xstormy16-desc.h`/`xstormy16-opc.h`, relocation codes like `BFD_RELOC_HI16/LO16`, regex support, and CGEN parse hooks in `CGEN_CPU_DESC`.
- Integration role, risks, study notes: handwritten overrides solve ambiguities CGEN cannot infer, especially label-vs-register memory operands and “small immediate” forms that must avoid relocations; regex generation is case-insensitive-by-construction rather than locale-sensitive; file is marked generated, so durable fixes belong in CGEN sources/templates, not direct edits.

## `sources/binutils-gdb/opcodes/xstormy16-desc.c`
- Purpose: CGEN-generated CPU description implementation for xstormy16: attributes, keyword tables, hardware/ifield/operand/instruction metadata, and CPU descriptor construction.
- Important symbols: attribute tables, keyword tables like `xstormy16_cgen_opval_gr_names`, hardware/ifield/operand tables, `xstormy16_cgen_insn_table`, `xstormy16_cgen_cpu_open`, `xstormy16_cgen_rebuild_tables`, and `xstormy16_cgen_cpu_close`.
- Dependencies/config: depends on CGEN core types from `opcode/cgen.h`, BFD endianness/arch lookup, `xstormy16-opc.h`, regex cleanup, and generated enums/macros from the matching header.
- Integration role, risks, study notes: this is the central metadata source that both assembler and disassembler consume; table rebuild filters hardware/operands by mach/isa but intentionally keeps all instructions to preserve better diagnostics; memory ownership is manual and spread across open/close paths, so lifetime bugs would show up as stale descriptor reuse or leaked keyword/regex state.

## `sources/binutils-gdb/opcodes/xstormy16-desc.h`
- Purpose: generated public header describing xstormy16 CGEN architecture constants, enums, attribute indices, operand/ifield/hardware IDs, and exported tables.
- Important symbols: architecture sizing (`CGEN_MIN_INSN_SIZE`, `CGEN_MAX_INSN_SIZE`, `CGEN_INT_INSN_P`), machine/ISA enums, register/condition keyword enums, operand/ifield/hardware enums, and declarations for keyword/tables like `xstormy16_cgen_opval_gr_names`.
- Dependencies/config: includes `opcode/cgen.h` and establishes the compile-time contract shared by generated assembler/disassembler code and any target-specific CGEN helpers.
- Integration role, risks, study notes: this header effectively defines the ABI between generated files; duplicated declaration of `xstormy16_cgen_opval_gr_Rb_names` is visible but harmless in C; because IDs are used as array indexes throughout generated code, enum stability matters.

## `sources/binutils-gdb/opcodes/xstormy16-dis.c`
- Purpose: CGEN-generated xstormy16 disassembler that opens/reuses CPU descriptors, reads instruction bytes, extracts fields via CGEN tables, and prints syntax-driven assembly text.
- Important symbols: `xstormy16_cgen_print_operand`, `print_normal`, `print_address`, `print_keyword`, `print_insn_normal`, `read_insn`, `print_insn`, `default_print_insn`, and public entry `print_insn_xstormy16`.
- Dependencies/config: consumes descriptor data from `xstormy16-desc.*`, opcode/build tables from `xstormy16-opc.h`, BFD endianness/arch data, and generic `disassemble_info` hooks.
- Integration role, risks, study notes: CPU descriptors are cached in a static linked list keyed by isa/mach/endian, which improves reuse but is process-global and never freed here; unknown instructions fall back to `*unknown*`; like the assembler side, this file is generated, so behavior changes should usually flow from CGEN tables/templates rather than manual edits.
