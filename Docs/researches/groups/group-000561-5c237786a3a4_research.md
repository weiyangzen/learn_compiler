## `sources/binutils-gdb/opcodes/m68hc11-opc.c`

Purpose: this file is the opcode database for Motorola 68HC11/68HC12/9S12X and XGATE in GNU opcodes. Its main output is `m68hc11_opcodes[]`, a large static table of `struct m68hc11_opcode` entries describing mnemonic, operand form, encoded opcode/page bits, instruction size, min/max cycles, CCR flag effects, CPU applicability, and XGATE mask; `m68hc11_num_opcodes` is derived from `TABLE_SIZE`.

Important symbols/configuration:
- CCR-composition macros like `M6811_NZVC_BIT`, plus flag-effect shorthands such as `CHG_NZVC`, `CLR_V_CHG_NZ`, `SET_Z_CLR_NVC`; these compress repetitive status-flag metadata into tuple initializers.
- Operand-format aliases map local names like `OP_IMM8`, `OP_IDX_2`, `OP_JUMP_REL16`, `OP_EXG_MARKER` onto constants from `opcode/m68hc11.h`, making the table readable while preserving encoded mode bits.
- The leading block comment documents field ordering for each initializer, which is critical because the table is positional, not designated.
- `m68hc12_alias[]` is a second compatibility table translating legacy 68HC11 mnemonics into 68HC12 source-level expansions, with `m68hc12_num_alias` as its count.

Dependencies/integration role:
- Depends on `opcode/m68hc11.h` for CPU bitmasks, operand encoding constants, CCR bit constants, and structure definitions.
- This file is pure data for assembler/disassembler logic elsewhere in binutils-gdb; consumers can match mnemonics, validate addressing modes, emit opcodes, report cycle counts, and expose aliases without hardcoding ISA rules.
- XGATE support is integrated into the same table, including different operand encodings (`M68XG_OP_*`) and masks used to prevent incorrect disassembly of pseudo forms.

Risks:
- The table is heavily manual and repetitive; duplicated mnemonics across CPUs/addressing modes make copy/paste errors easy.
- The file header explicitly notes S12X min/max cycles are not updated, so timing metadata is known incomplete.
- Several S12X `movb`/`movw` variants are commented out with a note that enabling them “causes a problem”, signaling known coverage gaps or decoder conflicts.
- Some entries use synonyms or alias-like duplicates (`asl`/`lsl`, `bcc`/`bhs`, XGATE pseudo 16-bit immediates), so downstream matching order matters.

Study notes:
- Read this as declarative ISA specification, not algorithmic code.
- The most useful anchors are the operand macros, CPU masks, and flag-effect macros; once understood, the giant table is mostly pattern expansion.
- Pay attention to page-prefix handling (`OP_PAGE2/3/4`) and CPU-specific opcode reuse, since identical mnemonics often map to different encodings by architecture.

## `sources/binutils-gdb/opcodes/m68k-dis.c`

Purpose: this is the Motorola 68k disassembler printer. It reads bytes through `disassemble_info`, matches them against `m68k_opcodes`, decodes operands, prints styled assembly text, and classifies instruction type for callers like `objdump`.

Important symbols/configuration:
- Static name tables: `fpcr_names`, `reg_names`, `reg_half_names`.
- Fetch/sign-extension helpers: `NEXTBYTE`, `NEXTWORD`, `NEXTLONG`, `NEXTULONG`, `NEXTSINGLE`, `NEXTDOUBLE`, `NEXTEXTEND`, `NEXTPACKED`; these centralize endian-aware reads and memory-fault handling.
- `struct private` holds the local fetch buffer (`MAXLEN` 22 bytes), current fetched extent, and instruction start address; `FETCH_DATA` and `fetch_data()` lazily pull more bytes via `info->read_memory_func`.
- Core decode helpers are `fetch_arg()` for bitfield extraction from opcode words, `m68k_valid_ea()` for effective-address legality masks, `print_base()`, `print_index_register()`, `print_indexed()` for EA formatting, and `print_insn_arg()` for the large operand-descriptor switch.
- `match_insn_m68k()` does a two-pass operand walk: first with `dummy_printer`/`dummy_print_address` to validate operands and consume extension words, then again to emit real output.
- `m68k_scan_mask()` buckets `m68k_opcodes` by top nibble on first use for faster lookup, filters by `arch_mask`, rejects ambiguous variants, and calls `match_insn_m68k()`.
- `print_insn_m68k()` is the exported entry point; it sets display defaults, derives CPU feature masks from `info->mach`, tries m68k/Coldfire decode paths, and falls back to `.short 0xNNNN` for unknown words.

Dependencies/integration role:
- Depends on GNU disassembler infrastructure (`disassemble.h`, `disassemble_info` callbacks and styles), `floatformat` for FPU immediate decoding, `cpu-m68k.h` for feature masks, and `opcode/m68k.h` for the opcode table schema/content.
- This is table-driven: operand descriptors embedded in `m68k_opcodes[].args` control most decode behavior, so the file is the interpreter for that mini-format.

Risks:
- The operand mini-language is compact but brittle; `print_insn_arg()` and `fetch_arg()` must stay synchronized with table encodings, and mismatches surface as internal opcode-table errors.
- Static lazy initialization of opcode buckets in `m68k_scan_mask()` is not obviously synchronized, so concurrent first use could be problematic in multithreaded consumers.
- `MAXLEN` is fixed at 22; correctness depends on all supported instruction forms fitting that buffer.
- Ambiguity handling is heuristic in several places (special-casing `div*`, FPU forms, `fmovem`, coprocessor ID), so table changes can alter chosen disassembly text.

Study notes:
- Start from `print_insn_m68k()` and follow the flow into `m68k_scan_mask()`, `match_insn_m68k()`, and `print_insn_arg()`.
- The key concepts are lazy fetching, operand-descriptor interpretation, and effective-address decoding; once those are clear, the rest is mostly dispatch and formatting policy.
- `m68k_valid_ea()` is especially important because it encodes architectural EA constraints independent of raw bit matching.
