## `sources/binutils-gdb/opcodes/d10v-dis.c`
- Purpose: D10V disassembler entrypoint and operand printer. It reads one 32-bit big-endian word, classifies it by format bits (`FM01/FM10/FM11`), and renders either one long instruction or two packed short instructions.
- Important symbols: `PC_MASK` preserves the D10V segmented 18-bit PC shape; `print_operand` handles register/immediate/address formatting and D10V-specific tokens like `@`, `@(`, `@-`, `+`, `-`; `dis_long`, `dis_2_short`, and `print_insn_d10v` are the main decode stages.
- Dependencies: Relies on `opcode/d10v.h` for `d10v_opcode`, `d10v_operand`, format/flag constants, opcode/operand tables, and predefined register metadata exported from `d10v-opc.c`. Uses `disassemble_info` callbacks for memory reads, address printing, and output.
- Integration role: This is the runtime consumer of the static D10V opcode/operand tables. `disassemble.c` selects `print_insn_d10v` for `bfd_arch_d10v`.
- Risks: Opcode matching is linear over `d10v_opcodes`; ambiguous table ordering matters. Address sign handling is manual and sensitive to operand bit widths. `need_paren` is a simple delayed close-paren flag, so formatting correctness depends on operand-table conventions.
- Study notes: Long-format register operands shift by an extra 15 bits in `LONG_L`. PC-relative address printing changes behavior when `INSN_HAS_RELOC` is set, bypassing `memaddr` adjustment.

## `sources/binutils-gdb/opcodes/d10v-opc.c`
- Purpose: Defines D10V register aliases, operand encodings, and the full opcode table used by assembler/disassembler code.
- Important symbols: `d10v_predefined_registers[]` maps canonical and preferred names (`sp`, `link`, control-register aliases); `d10v_reg_name_cnt()` exposes table length; `d10v_operands[]` defines bit width, shift, and flags for operand kinds; `d10v_opcodes[]` is the instruction database.
- Dependencies: Uses `opcode/d10v.h` structure/flag definitions. Consumed directly by `d10v-dis.c` and likely by the assembler side in other files not shown.
- Integration role: Central declarative ISA description for D10V. The disassembler searches this table by `(mask & insn) == opcode` and then uses operand indices to format fields.
- Risks: Matching depends on table order for overlapping masks; the file explicitly documents one such dependency (`sac/sachi` before `rac/rachi`). Duplicate alias entries and fake opcodes (`OPCODE_FAKE`) are intentional but easy to mishandle in tooling.
- Study notes: Operand-table macros (`RSRC`, `RDST`, etc.) are local symbolic indices only for table construction. Fake opcodes encode family/group metadata rather than directly decodable instructions.

## `sources/binutils-gdb/opcodes/d30v-dis.c`
- Purpose: D30V disassembler for both short and long instruction forms, including paired short instructions with issue-direction markers.
- Important symbols: `lookup_opcode` searches opcode and format tables by extracted opcode fields (`op1`, `op2`, `mod`); `extract_value` reconstructs operand fields and special 32-bit long immediates; `print_insn` formats mnemonic suffixes, ECC conditions, operands, reloc-sensitive addresses, and control-register forms; `print_insn_d30v` is the public entrypoint.
- Dependencies: Pulls tables and metadata from `opcode/d30v.h`/`d30v-opc.c`, plus i18n/error helpers from `opintl.h` and `libiberty.h`.
- Integration role: Runtime decoder for the declarative D30V opcode/format/operand tables. Selected by `disassemble.c` for `bfd_arch_d30v`.
- Risks: `lookup_opcode` depends on opcode-table grouping by `(op1, op2)` and format ordering. Control-register decoding uses an extra operand as an `id` selector and aborts on unexpected values. Long-vs-short selection depends on reading a second 32-bit word and checking `FM01`.
- Study notes: `show_ext == 2` triggers `.s`/`.l` suffix emission when an opcode has both short and long forms. PC-relative operands are handled per-operand, not just per-instruction, because relocation semantics differ within the same opcode family.

## `sources/binutils-gdb/opcodes/d30v-opc.c`
- Purpose: Static ISA description for D30V: register aliases, opcode table, operand descriptors, format descriptors, and condition/ECC name tables.
- Important symbols: `pre_defined_registers[]`, `reg_name_cnt()`, `d30v_opcode_table[]`, `d30v_operand_table[]`, `d30v_format_table[]`, `d30v_ecc_names[]`, `d30v_cc_names[]`.
- Dependencies: Uses `opcode/d30v.h` for type definitions and constants. Consumed by `d30v-dis.c` and likely assembler logic elsewhere.
- Integration role: This is the authoritative mapping from instruction encoding to names, operands, and execution-unit/flag metadata. `lookup_opcode` in the disassembler traverses `d30v_opcode_table` and then `d30v_format_table`.
- Risks: Correct decoding depends on sorted/grouped opcode entries and on format-table modifier discrimination. The `Fake` operand exists purely to carry encoded selector bits for `mvfsys/mvtsys`; generic consumers must not print it.
- Study notes: Operand descriptors separate bit size from bit position and flags like `OPERAND_PCREL`, `OPERAND_SHIFT`, `OPERAND_CONTROL`, which makes the disassembler largely table-driven. Multiple format variants reuse the same opcode mnemonic with different operand layouts.

## `sources/binutils-gdb/opcodes/dep-in.sed`
- Purpose: Sed postprocessor for dependency-file text generation.
- Important symbols/configuration: Joins backslash-continued lines (`:loop`, `/\\$/N`), normalizes substituted include paths (`@BFD_H@`, `@INCDIR@`, `@TOPDIR@/include`, `@BFDDIR@`, `@SRCDIR@`), strips specific intl header deps, trims whitespace, then rewrites output into make-style continued lines prefixed by `A`.
- Dependencies: Assumes upstream dependency output contains those placeholders and path patterns. Intended for build-system use rather than runtime code.
- Integration role: Part of opcodes build plumbing, likely transforming generated dependency fragments into make-consumable format.
- Risks: Pattern substitutions are brittle by exact string shape; unexpected path formats or whitespace could alter dependency output incorrectly.
- Study notes: The last substitutions intentionally explode a single normalized line into multi-line backslash-terminated make syntax via `s/ / \\\nB/g`.

## `sources/binutils-gdb/opcodes/dis-buf.c`
- Purpose: Generic `disassemble_info` helpers for buffer-backed disassembly.
- Important symbols: `buffer_read_memory` bounds-checks reads against `buffer_vma`, `buffer_length`, `octets_per_byte`, and optional `stop_vma`; `perror_memory` reports out-of-bounds addresses; `generic_print_address`, `generic_symbol_at_address`, and `generic_symbol_is_valid` provide default callbacks.
- Dependencies: Uses `dis-asm.h` types and callback conventions, plus `opintl.h` for translatable diagnostics.
- Integration role: Default low-level implementation used by `init_disassemble_info` in `dis-init.c`. Architecture-specific disassemblers call the installed callbacks through `disassemble_info`.
- Risks: Bounds math mixes address-space offsets and octet counts; correctness depends on `octets_per_byte` and `buffer_length` being initialized coherently. Error reporting assumes all failures from `buffer_read_memory` are `EIO`.
- Study notes: The read helper deliberately uses `EIO` because GDB expects it.

## `sources/binutils-gdb/opcodes/dis-init.c`
- Purpose: Zero-initialize and seed a `disassemble_info` with default libopcodes callbacks and baseline metadata.
- Important symbols: `init_disassemble_info` sets unknown BFD flavour/arch/endian defaults, installs `buffer_read_memory`, `perror_memory`, generic address/symbol callbacks, initializes stream/printf hooks, and resets styled-output state.
- Dependencies: Depends on `dis-asm.h`, `bfd.h`, and helper functions from `dis-buf.c`.
- Integration role: Standard constructor-like setup before target-specific customization through `disassemble_init_for_target`.
- Risks: Callers must still fill architecture/endian/buffer fields appropriately; otherwise later decode and buffer reads will misbehave.
- Study notes: `endian_code` is initialized to match `endian`, but some targets override instruction endianness separately later.

## `sources/binutils-gdb/opcodes/disassemble.c`
- Purpose: Central architecture dispatch and target-specific initialization/freeing for libopcodes disassemblers, plus option-string utilities and assertion/error helpers.
- Important symbols: `disassembler()` maps `bfd_architecture` to `print_insn_*` or target factory functions; `disassembler_usage()` prints per-target option help; `disassemble_init_for_target()` mutates `disassemble_info` for targets needing relocations, styled output, skip-zero behavior, or private state; `disassemble_free_target()` frees target-private allocations; `remove_whitespace_and_extra_commas()` and `for_each_disassembler_option()` process option strings; `opcodes_assert()` and `disassemble_set_printf()` are utility helpers.
- Dependencies: Includes internal `disassemble.h`, `safe-ctype.h`, and `opintl.h`; depends on many target-specific printers/init/free helpers conditionally compiled by `ARCH_*` macros.
- Integration role: This is the top-level routing layer between BFD architecture selection and concrete disassembler implementations.
- Risks: Large compile-time switch table must stay synchronized with `ARCH_all` defines and available target objects. Some branches mutate `info->private_data`; cleanup symmetry matters.
- Study notes: D10V and D30V are simple cases here: `bfd_arch_d10v -> print_insn_d10v`, `bfd_arch_d30v -> print_insn_d30v`, with no extra per-target init/free logic shown.

## `sources/binutils-gdb/opcodes/disassemble.h`
- Purpose: Internal libopcodes header declaring architecture disassembler entrypoints, selected factory/free helpers, and the internal assertion macro.
- Important symbols: `print_insn_*` prototypes for many targets, `csky_get_disassembler`, `rl78_get_disassembler`, `disassemble_free_riscv`, `disassemble_free_powerpc`, `opcodes_assert`, and `OPCODES_ASSERT`.
- Dependencies: Includes public `dis-asm.h`; consumed by `disassemble.c` and target implementations that need cross-file declarations.
- Integration role: Provides the shared internal ABI for dispatch code and target object files.
- Risks: Prototype drift would break build/link compatibility across many conditionally compiled targets.
- Study notes: This header is intentionally internal to the opcodes library, not a public frontend header.

## `sources/binutils-gdb/opcodes/dlx-dis.c`
- Purpose: Hand-written DLX disassembler that decodes a 32-bit big-endian word into several instruction families by trial.
- Important symbols: Global decode scratch vars (`opc`, `rs1`, `rs2`, `rd`, `imm16`, `imm26`, `func`, `current_insn_addr`); extract helpers like `dlx_get_opcode`; family decoders `dlx_r_type`, `dlx_load_type`, `dlx_store_type`, `dlx_aluI_type`, `dlx_br_type`, `dlx_jmp_type`, `dlx_jr_type`; public entrypoint `print_insn_dlx`.
- Dependencies: Uses `opcode/dlx.h` opcode/function macros and `disassemble.h`. Output goes through `disassemble_info` callbacks.
- Integration role: Standalone decoder selected by `disassemble.c` for `bfd_arch_dlx`.
- Risks: Uses global mutable state, so it is not reentrant/thread-friendly in isolation. Opcode recognition is table-by-table linear search. Some formatting/padding logic is ad hoc (`operand_deliminator`).
- Study notes: Branch/jump immediates are manually sign-extended and converted to absolute target addresses using `current_insn_addr + 4`. Unrecognized encodings print `<Unrecognized Opcode>` rather than raw `.long`.

## `sources/binutils-gdb/opcodes/epiphany-asm.c`
- Purpose: CGEN-generated Epiphany assembler frontend: operand parsers, regex builder for syntax filtering, generic syntax-driven instruction parsing, and instruction assembly selection.
- Important symbols: Custom parsers `parse_shortregs`, `parse_simm_not_reg`, `parse_uimm_not_reg`, `parse_postindex`, `parse_imm8`, `parse_imm16`, `parse_branch_addr`; dispatch hook `epiphany_cgen_parse_operand`; setup hook `epiphany_cgen_init_asm`; regex builder `epiphany_cgen_build_insn_regex`; syntax parser `parse_insn_normal`; main assembler selector `epiphany_cgen_assemble_insn`.
- Dependencies: Heavy CGEN dependency surface: `epiphany-desc.h`, `epiphany-opc.h`, keyword tables, CGEN parse/insert hooks, regex APIs, BFD relocation codes, and libiberty helpers.
- Integration role: Converts textual Epiphany assembly into parsed `CGEN_FIELDS` and encoded instruction bytes, deferring actual field insertion to generated CGEN insert functions.
- Risks: Parsing rules deliberately reject register-looking operands in some immediate contexts to avoid ambiguous forms like immediate-vs-register `mov`. Relocation support is operand-specific and easy to get wrong if syntax or operand definitions drift.
- Study notes: `%high(...)` and `%low(...)` are special-cased in `parse_imm16`. Branch-address parsing insists on PC-relative reloc semantics, even converting numeric literals into a `.+offset` form to reuse address parsing.

## `sources/binutils-gdb/opcodes/epiphany-desc.c`
- Purpose: CGEN-generated Epiphany machine description and runtime CPU-table builder.
- Important symbols/configuration: Attribute tables (`epiphany_cgen_*_attr_table`), ISA/mach tables, register keyword tables (`epiphany_cgen_opval_*`), hardware/ifield/operand/instruction tables, multi-ifield definitions for split virtual operands, CPU descriptor lifecycle (`epiphany_cgen_cpu_open`, `_open_1`, `_close`), and rebuild helpers (`build_hw_table`, `build_ifield_table`, `build_operand_table`, `build_insn_table`, `epiphany_cgen_rebuild_tables`).
- Dependencies: Built on CGEN core types/macros from `epiphany-desc.h` and `opcode/cgen.h`, plus regex cleanup and libiberty allocation.
- Integration role: This is the generated declarative backbone for Epiphany assembler/disassembler behavior. `epiphany-asm.c` and `epiphany-dis.c` both open CPU descriptors and consume these tables.
- Risks: Generated tables are dense and index-sensitive; many structures depend on enum values matching table positions. Instruction/operand support filtering depends on mach/isa bitsets and correct rebuild logic.
- Study notes: Virtual multi-ifields model split encodings like 16-bit immediates assembled from multiple bit ranges (`IMM8` + `IMM_27_8`) and 6-bit register numbers split across “x” and base fields.

## `sources/binutils-gdb/opcodes/epiphany-desc.h`
- Purpose: Generated public CPU-description header for Epiphany CGEN users.
- Important symbols: Architecture constants (`CGEN_ARCH`, min/max insn sizes, `CGEN_INT_INSN_P`, `CGEN_MNEMONIC_OPERANDS`), large enum sets for opcodes/conditions/register names/mach/isa/ifields/hardware/operands/insn attributes, attribute accessor macros, max counts (`MAX_ISAS`, `MAX_MACHS`, `MAX_IFLD`, `MAX_HW`, `MAX_OPERANDS`), and external declarations for keyword/hardware tables.
- Dependencies: Includes `opcode/cgen.h` after defining Epiphany-specific enum/macros that CGEN core code uses.
- Integration role: Shared ABI contract tying generated assembler/disassembler code to CGEN runtime and table layouts.
- Risks: This header is highly coupled to generated `.c` files; any manual edits would be unsafe. Duplicate extern declaration for `epiphany_cgen_opval_gr_names` is visible and likely harmless but notable.
- Study notes: Many operand kinds are virtual or semantic-only, reflecting CGEN’s separation between syntax-visible operands and actual encoded fields.

## `sources/binutils-gdb/opcodes/epiphany-dis.c`
- Purpose: CGEN-generated Epiphany disassembler frontend and generic operand printer.
- Important symbols: `epiphany_print_insn` performs base fetch and sizing; custom printers `print_postindex`, `print_simm_not_reg`, `print_uimm_not_reg`; operand dispatcher `epiphany_cgen_print_operand`; setup `epiphany_cgen_init_dis`; generic printers `print_normal`, `print_address`, `print_keyword`, `print_insn_normal`; low-level read/decode helpers `read_insn`, `print_insn`; public entrypoint `print_insn_epiphany`.
- Dependencies: Uses CGEN tables and extract/lookup machinery from `epiphany-desc.h`/`epiphany-opc.h`, plus BFD arch lookup and libopcodes callback APIs.
- Integration role: Runtime disassembler for Epiphany, with CPU-descriptor caching keyed by ISA/mach/endian. `disassemble.c` dispatches to `print_insn_epiphany`.
- Risks: CPU descriptor caching is static process-global state; changes in `info->private_data`, mach, or endian must match cache keys precisely. Unknown instructions fall back to `*unknown*` and default instruction size, so bad table matches can affect stream resynchronization.
- Study notes: The decode path first hashes possible instructions from the raw bytes, then validates base masks, extracts fields, and prints syntax-driven output. PC-relative operands are printed through `print_address_func` when operand attrs mark them as reloc/PC-relative.
