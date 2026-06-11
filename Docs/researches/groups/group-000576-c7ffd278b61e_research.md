## `sources/binutils-gdb/opcodes/rx-dis.c`
- Purpose: RX disassembler entry point. It bridges `disassemble_info` memory reads to `rx_decode_opcode`, then renders the decoded opcode’s syntax template and operands.
- Important symbols: `RX_Data` tracks current PC and `disassemble_info`; `struct private` holds a `SIGJMP` bailout; `rx_get_byte` is the byte-fetch callback; the `*_names` tables and `get_*` helpers map decoded enum/register values to printable names; `print_insn_rx` is the exported frontend.
- Dependencies: GNU disassembler APIs from `bfd.h`/`dis-asm.h`, RX decode/types from `opcode/rx.h`, translation helpers from `opintl.h`, and `libiberty` for `ARRAY_SIZE`.
- Integration role: `print_insn_rx` is the target-specific hook. It uses the decoder’s `opcode.syntax` mini-format plus `opcode.op[]` metadata to print immediates, registers, memory forms, flags, conditions, and RX-specific bitfield formatting (`%bf` case).
- Risks: decode failure uses `setjmp`/`longjmp`, so cleanup paths are intentionally bypassed; illegal-instruction detection indexes `register_names[opcode.op[i].reg]` directly, so correctness depends on `rx_decode_opcode` not producing out-of-range register numbers; unknown operand types degrade to `[???]` rather than a structured error.
- Study notes: the syntax printer supports modifiers before operand slots (`%S`, `%x`, `%a`), and size suffix emission is operand-type-sensitive for indirect operands only.

## `sources/binutils-gdb/opcodes/s12z-dis.c`
- Purpose: S12Z text renderer. It wraps the target-independent memory abstraction expected by the decoder, calls `decode_s12z`, then formats mnemonics, size suffixes, and operands.
- Important symbols: `struct mem_read_abstraction` adapts `disassemble_info` to `mem_read_abstraction_base`; `registers[]` defines register names and widths; `mnemonics[]` maps `enum optr` to strings; `opr_emit_disassembly` prints each operand class; `print_insn_s12z` is the disassembler entry point.
- Dependencies: `opcode/s12z.h` and `s12z-opc.h` for decode structures/enums, plus BFD/disassembler callbacks including `symbol_at_address_func`.
- Integration role: this file is the presentation layer for `decode_s12z`. It resolves PC-relative/simple addresses through `decode_possible_symbol`, emits memory syntax like `(disp,reg)` or `[reg]`, and frees decoder-allocated operand objects after printing.
- Risks: `mnemonics[(long)operator]` assumes the returned operator is in range; `info->flags |= 0x2` uses a raw flag bit as local output state; printing behavior for malformed operands is best-effort rather than rejecting the instruction.
- Study notes: suffix emission is two-stage: use instruction `osize` when present, otherwise synthesize a suffix by scanning operand `osize` values.

## `sources/binutils-gdb/opcodes/s12z-opc.c`
- Purpose: core S12Z decoder. It defines operand factories, variable-length operand parsing, special-case instruction decoders, and the page1/page2 opcode dispatch tables used by `decode_s12z`.
- Important symbols: `opr_pb[]` and `enum OPR_MODE` describe postbyte-encoded addressing modes; `page1[]`/`page2[]` are the main decode tables; `create_*_operand` constructors allocate typed operands; `x_opr_decode_with_size` is the main OPR parser; specialized decoders/discriminators handle multiply, bit-manipulation, shifts, loop primitives, bitfields, and `exg/sex`; `decode_operation` and `decode_s12z` are the top-level orchestration points.
- Dependencies: `s12z-opc.h` operand model, BFD memory types, and register-width metadata via `registers[...]` usage visible in this subset. The file also relies on caller-provided `mem_read_abstraction_base` callbacks.
- Integration role: this is the semantic layer beneath `s12z-dis.c`. It converts raw instruction bytes into `enum optr`, instruction size metadata, and heap-allocated operand objects that the printer later owns and frees.
- Risks: many malformed/unknown internal states call `abort()` or `printf`+`abort()` instead of returning a recoverable decode error; partial decode failures can leave already-allocated operands for the caller to manage; sign-extension code such as `value -= 1u << (size * 4) << (size * 4)` is non-obvious and worth close auditing; table-driven logic is dense, so off-by-one errors in operand byte counts would cascade.
- Study notes: the file is heavily data-driven. A good reading order is `decode_s12z` -> `page1/page2` -> `x_opr_n_bytes`/`x_opr_decode_with_size` -> special decoders (`mul_*`, `bm_*`, `shift_*`, `loop_*`, `bit_field_*`).

## `sources/binutils-gdb/opcodes/s12z-opc.h`
- Purpose: shared decoder/printer interface for S12Z. It defines the abstract memory-reader API, operator enum, operand classes, operand structs, and the `decode_s12z` prototype.
- Important symbols: `struct mem_read_abstraction_base`; `enum optr` including real mnemonics plus `OPBASE_*` discriminator hints; `enum op_reg_mutation`; `enum opnd_class`; base `struct operand` and typed operand subclasses for immediates, registers, simple memory, complex memory, and bitfields.
- Dependencies: BFD scalar types and `stdbool.h`.
- Integration role: `s12z-dis.c` uses these types to print operands, and `s12z-opc.c` uses them to allocate and return decoded instruction state.
- Risks: ownership is manual. The API contract explicitly requires callers to initialize `*n_operands` appropriately and free all returned operands; misuse would leak memory or print stale operands.
- Study notes: `osize` is central. It is attached to operands as decode-time metadata and later influences suffix printing and some memory/register formatting decisions.

## `sources/binutils-gdb/opcodes/s390-dis.c`
- Purpose: S/390 disassembler frontend. It parses per-disassembler options, matches a 2/4/6-byte instruction against `s390_opcodes`, extracts operands from bitfields, and prints styled output.
- Important symbols: global option state (`opc_index`, `current_arch_mask`, `option_use_insn_len_bits_p`, `option_print_insn_desc`); `disassemble_init_s390`; `s390_insn_length`; `s390_extract_operand`; `skip_optargs_*`; `s390_print_insn_with_opcode`; `print_insn_s390`; option metadata helpers at the end.
- Dependencies: opcode tables and operand descriptors from `opcode/s390.h`/`s390-opc.c`, styled disassembly APIs, BFD section flags, and `libiberty` allocation helpers in the option-reporting path.
- Integration role: this is the runtime consumer of the generated/static S/390 opcode metadata. It also populates `disassemble_info` branch metadata (`insn_type`, `target`) for control-flow visualization.
- Risks: the option and opcode-index state is file-global, so initialization is not obviously thread-safe or per-instance; option parsing uses prefix checks (`startswith`), which is permissive; unknown-instruction fallback is formatting-oriented rather than diagnostic and depends on section flags plus optional length-bit behavior.
- Study notes: most of the sophistication is in operand extraction and omission rules, not opcode lookup. Optional operands can disappear when trailing values decode to zero.

## `sources/binutils-gdb/opcodes/s390-mkopc.c`
- Purpose: build-time generator for the S/390 opcode table. It reads opcode descriptions from `stdin`, expands conditional mnemonic aliases, sorts entries, and emits C source for `s390-opc.tab`.
- Important symbols: `struct op_struct`; `createTable`; `insertOpcode`; `insertExpandedMnemonic`; `s390_cond_extensions`/`s390_crb_extensions`; `dumpTable`; `main`.
- Dependencies: `opcode/s390.h` for CPU, mode, and flag constants. The program assumes a strict textual input format and emits C directly with `printf`.
- Integration role: this is the source-generation step behind the `#include "s390-opc.tab"` in `s390-opc.c`. Its sort order determines how the runtime disassembler finds the “best” opcode match.
- Risks: fixed-size buffers and manual `sscanf` parsing make the generator input-format-sensitive; `malloc`/`realloc` results are not checked; the generator mutates opcode strings in place during expansion/output; malformed mnemonic tag handling is custom and easy to break if the source format changes.
- Study notes: conditional mnemonic expansion is driven by `*` and `$` tags inside mnemonic names, replacing an opcode-mask nibble and appending description suffixes before insertion.

## `sources/binutils-gdb/opcodes/s390-opc.c`
- Purpose: central S/390 opcode metadata module. It defines operand descriptors, instruction-format macros, `.insn` format blueprints, and then includes the generated opcode table.
- Important symbols: `s390_operands[]`; the operand index macros (`R_*`, `F_*`, `V_*`, `D_*`, `I*`, `U*`, `J*`); `OP8`/`OP16`/`OP32`/`OP48`; large `INSTR_*` and `MASK_*` macro families; `s390_opformats[]`; `s390_num_opformats`; `#include "s390-opc.tab"`.
- Dependencies: `opcode/s390.h` and the generated `s390-opc.tab`.
- Integration role: this file is the data backbone for both disassembly and assembly. `s390-dis.c` uses `s390_operands[]` and `s390_opcodes[]`; assemblers can use `s390_opformats[]` for `.insn`-style encoding.
- Risks: correctness is macro- and data-heavy rather than algorithmic, so mistakes are hard to spot in review; the generated include is a hard dependency; many format/mask pairs are visually similar, making drift easy when the ISA evolves.
- Study notes: `s390_operands[]` encodes field width, bit offset, and semantic flags only. All extraction/printing policy lives elsewhere, which keeps this file purely declarative.

## `sources/binutils-gdb/opcodes/score-dis.c`
- Purpose: Score architecture disassembler for Score3, with delegation to `s7_print_insn` for Score7. It decodes 16-, 32-, and 48-bit instruction encodings and prints them from a large template table.
- Important symbols: `score_opcodes[]` template table; `score_regname`/`regnames`; `print_insn_score16`, `print_insn_score32`, `print_insn_score48`; `s3_print_insn`; `score_get_arch`; `print_insn_big_score` and `print_insn_little_score`.
- Dependencies: BFD64-only build path, ELF Score headers, `disassemble_info`, and external `s7_print_insn`. The file embeds its own opcode table instead of referencing a separate generated structure.
- Integration role: it is both decoder and renderer for Score3. `s3_print_insn` determines instruction length via parity/layout bits, strips parity, and dispatches to the width-specific printer; the public `print_insn_*_score` functions select Score3 vs Score7 and endianness.
- Risks: many failure paths call `abort()` unless simulator-specific fallbacks are compiled in, so malformed bytes can be fatal in non-simulator builds; the instruction template mini-language is powerful but brittle; the file duplicates opcode-table data also visible in `score-opc.h`.
- Study notes: branch/immediate formatting is handwritten from bit slices in template escapes like `%b`, `%j`, `%m`, and `%bitstart-bitendr`. Understanding the parity stripping is key before reading the per-width printers.

## `sources/binutils-gdb/opcodes/score-opc.h`
- Purpose: header-local Score opcode table and template definitions. It exposes `struct score_opcode` plus a large `static score_opcodes[]` initializer.
- Important symbols: `struct score_opcode` and the opcode/template table itself. The templates use the same mini-language seen in `score-dis.c`.
- Dependencies: `bfd_vma` must be available from includers; otherwise this header is self-contained data.
- Integration role: it appears to provide the Score opcode table to translation units that want a compile-time-local copy rather than linking to a single definition.
- Risks: because the table is `static` in a header, every includer gets a private copy; this is easy to let drift from the separate table embedded in `score-dis.c`, and visible differences already exist in this subset; unlike `score-dis.c`, the visible table here does not end with a `{0,0,NULL}` sentinel, so any sentinel-based iteration would require extra care.
- Study notes: this header is data only. If researching Score behavior, compare it against `score-dis.c` carefully instead of assuming the copies are identical.
