# Research: sources/binutils-gdb/opcodes/m68k-dis.c

Source group: `group-000561-5c237786a3a4`
Grouped report: `Docs/researches/groups/group-000561-5c237786a3a4_research.md`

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
