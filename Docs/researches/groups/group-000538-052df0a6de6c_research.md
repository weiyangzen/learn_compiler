## `sources/binutils-gdb/opcodes/avr-dis.c`
- Purpose: AVR target disassembler entry point for libopcodes; decodes a 16-bit base word plus optional second word into mnemonic, operands, comments, and branch/call metadata for `disassemble_info`.
- Important symbols: `struct avr_opcodes_s` describes table entries loaded from `opcode/avr.h`; `avr_operand` decodes constraint letters into textual operands and side effects like `info->insn_type`; `avrdis_opcode` reads one 16-bit little-endian word; `print_insn_avr` does table matching, operand formatting, and styled output.
- Configuration/encoding model: decoding is table-driven via `avr_opcodes[]`, with masks lazily derived once from textual bit patterns in `opcode->opcode`; special handling exists for tiny ISA filtering (`AVR_ISA_TINY` vs `bfd_mach_avrtiny`) and for `AVR_DISP0_P` aliasing `ldd/std` forms to `ld/st`.
- Dependencies: relies on `disassemble.h` styles/callbacks, `bfd_getl16`, `xmalloc`, localization via `_()`, and AVR-specific macros from `opcode/avr.h`.
- Integration role: fills `disassemble_info` branch metadata (`dis_jsr`, `dis_branch`, `dis_condbranch`, targets) and optionally prints symbolic addresses via `print_address_func`, so objdump/GDB can annotate control flow.
- Risks/study notes: static globals (`comment_start`, `avr_bin_masks`, `initialized`) make initialization process non-reentrant; operand decoding mixes formatting with semantic side effects; several operand cases depend on external macros like `AVR_UNDEF_P` and `REGISTER_P`, so correctness is split across this file and generated opcode metadata.

## `sources/binutils-gdb/opcodes/bfin-dis.c`
- Purpose: full Blackfin disassembler, converting 16-bit and 32-bit instruction words into textual assembly, including multi-issue parallel packets and pseudo-debug instructions.
- Important symbols: `constant_formats[]` plus `fmtconst`/`fmtconst_val` normalize immediates, PC-relative addresses, scaling, sign extension, and symbol printing; large register enum/tables map encoded register groups to names; `_print_insn_bfin` dispatches by opcode masks; `print_insn_bfin` wraps it and handles parallel issue formatting.
- Configuration/decoding structure: decoding is handwritten and mask-dispatch based, with many `decode_*` helpers for instruction families (`ProgCtrl`, loads/stores, ALU, DSP32 MAC/shift/ALU, loop setup, linkage, pseudo debug). `struct private` carries current word, comment state, and “parallel decode” mode.
- Dependencies: depends heavily on generated bit-position macros from `opcode/bfin.h`, `disassemble_info` memory/output hooks, and BFD little-endian word extraction via `bfd_getl16`.
- Integration role: target-specific formatter for libopcodes, also doing light semantic reconstruction such as combined immediate comments, inferred 32-bit register values via `saved_state`, and legality checks for parallel instruction bundles.
- Risks: very large if/else decode ladders are brittle and hard to audit; many functions silently return `0` for invalid encodings, pushing legality decisions upward; `saved_state` is process-global static state, so cross-disassembly reuse is implicit and not thread-safe.
- Study notes: this file mixes three concerns in one place: decode legality, textual pretty-printing, and partial architectural state tracking; the dispatch order in `_print_insn_bfin` is critical because overlapping masks rely on first-match behavior.

## `sources/binutils-gdb/opcodes/bpf-dis.c`
- Purpose: BPF disassembler frontend supporting two presentation dialects, classic mnemonic syntax and pseudo-C syntax.
- Important symbols: global settings `asm_dialect`, `asm_bpf_version`, and `asm_obase`; `print_bpf_disassembler_options` exposes `-M` options; `parse_bpf_dis_option(s)` updates globals; `print_register` adapts register spelling by template tag; `print_insn_bpf` reads 8 or 16 bytes, chooses ISA version, matches opcode, and expands template tags.
- Configuration model: ISA version can come from `-M v1/v2/v3/v4/xbpf` or from ELF `e_flags & EF_BPF_CPUVER`; number base is configurable via `hex/oct/dec`; syntax comes from opcode templates selected by `asm_dialect`.
- Dependencies: uses `opcode/bpf.h` helpers like `bpf_match_insn` and field extractors, ELF header access via `elf_elfheader`, BFD endianness and memory hooks, and styled output callbacks from `disassemble_info`.
- Integration role: bridges generic disassembler I/O with the BPF opcode table by expanding `%` tags such as destination/source registers, 16-bit offsets, 32-bit immediates, and split 64-bit immediates.
- Risks: disassembler settings are file-static and persist across calls/targets; options are reparsed by mutating `info->disassembler_options = NULL`; ELF-version auto-detection leaves `asm_bpf_version` sticky once set, which can surprise multi-file reuse.
- Study notes: template-driven emission is compact but tightly coupled to tag conventions in `bpf_opcodes[]`; `%i64` handling is the only path that extends instruction size from 8 to 16 bytes.

## `sources/binutils-gdb/opcodes/bpf-opc.c`
- Purpose: central BPF opcode table plus encoding/decoding helpers used by both assembler-side matching and disassembler-side field extraction.
- Important symbols: `bpf_opcodes[]` is the canonical ordered opcode database with normal/pseudoc templates, minimum ISA version, mask, and opcode bits; `bpf_handle_endianness` rewrites field layout for little-endian BPF; `bpf_match_insn` scans the table; `bpf_extract_*` helpers decode src/dst/offset/immediates; `bpf_get_opcode` provides indexed access.
- Configuration/data model: instruction identity is mask-and-value based, with per-entry ISA version gating; comments explicitly require the table to stay sorted because matching/parsing depend on sequential order.
- Dependencies: depends on `opcode/bpf.h` for `struct bpf_opcode`, instruction IDs, mask constants, and instruction field meanings.
- Integration role: this is the shared ABI-like description layer for BPF instruction formats; `bpf-dis.c` depends on it for both recognition and operand extraction.
- Risks: `bpf_match_insn` is linear search, so precedence and alias behavior are entirely table-order dependent; static globals are absent here, but correctness depends on the table staying sorted and on `version` being initialized sensibly by callers.
- Study notes: little-endian handling is not byte-swapping the full 64-bit word uniformly; it reorders BPF’s field groups (`code`, `dst/src`, `offset16`, `imm32`) to normalize later bit extraction.

## `sources/binutils-gdb/opcodes/cgen-asm.c`
- Purpose: generic CGEN assembler-side support shared by generated target assemblers, mainly hash-table construction and primitive operand parsing/validation helpers.
- Important symbols: `cgen_set_parse_operand_fn`/`cgen_init_parse_operand` manage the target callback; `build_asm_hash_table` populates mnemonic hash chains from compiled-in and runtime-added instructions; `cgen_asm_lookup_insn` queries that table; `cgen_parse_keyword`, `cgen_parse_signed_integer`, `cgen_parse_unsigned_integer`, `cgen_parse_address` provide reusable parsing shims; `cgen_validate_*` report range errors.
- Configuration model: instruction lookup is driven by target-supplied `asm_hash_p`/`asm_hash`; runtime-added instructions and macro-insns are appended after built-ins, with later additions preferred.
- Dependencies: uses `opcode/cgen.h` types/tables/callbacks, BFD reloc/result types, `safe-ctype`, and `libiberty` allocation.
- Integration role: sits below generated `cgen-asm.in` output; target assemblers use this file for mnemonic indexing and default operand parsing paths while supplying architecture-specific parse callbacks.
- Risks: several helpers return pointers to static buffers for diagnostics; hash tables are lazily built and stored in `CGEN_CPU_DESC`, so lifetime and reuse are descriptor-scoped; signed-integer parsing includes a special 64-bit host sign-extension fix that is subtle but necessary.
- Study notes: this file is infrastructure, not syntax-specific logic; the most important contract is the callback shape of `parse_operand_fn`, which all target-generated assemblers rely on.

## `sources/binutils-gdb/opcodes/cgen-asm.in`
- Purpose: machine-generated template for target-specific CGEN assembler frontends, covering regex prefiltering, syntax-driven parsing, and final instruction selection/insertion.
- Important symbols: `@arch@_cgen_build_insn_regex` converts mnemonic/syntax descriptions into case-stable regexes; `parse_insn_normal` walks a `CGEN_SYNTAX` stream and delegates operands to `cd->parse_operand`; `@arch@_cgen_assemble_insn` hashes by mnemonic, regex-filters candidates, parses fields, inserts encoding bits, and returns the matched `CGEN_INSN`.
- Configuration model: target hooks are injected via macros/placeholders such as `@arch@`, `@prefix@`, `CGEN_PARSE_FN`, `CGEN_INSERT_FN`, `CGEN_ASM_LOOKUP_INSN`, and optional support/relaxation macros.
- Dependencies: requires target-generated descriptor/opcode headers plus generic CGEN services, POSIX regex (`xregex.h`), and libiberty.
- Integration role: this is the glue between target-generated opcode metadata and generic assembler plumbing; per-architecture generated files instantiate this template.
- Risks: regex filtering is only a lexical precheck and can reject/accept based on syntax approximation; error reporting varies with `CGEN_VERBOSE_ASSEMBLER_ERRORS`; parsing assumes mnemonic-first syntax and limited backtracking.
- Study notes: the syntax stream model is central: mnemonic marker, literal characters, and operand fields are all traversed uniformly; the regex builder explicitly avoids locale-sensitive case-insensitive regex matching.

## `sources/binutils-gdb/opcodes/cgen-bitset.c`
- Purpose: tiny utility layer for `CGEN_BITSET`, used to track ISA sets and related capability masks in CGEN infrastructure.
- Important symbols: creation/init (`cgen_bitset_create`, `cgen_bitset_init`), mutation (`cgen_bitset_clear`, `cgen_bitset_add`, `cgen_bitset_set`), queries (`cgen_bitset_contains`, `cgen_bitset_compare`, `cgen_bitset_intersect_p`), copy/union (`cgen_bitset_copy`, `cgen_bitset_union`).
- Data model: bits are stored big-endian within each byte (`1 << (7 - bit_ix)`), and allocated length is `(bit_count / 8) + 1`, giving one spare byte for non-multiple-of-8 sizes.
- Dependencies: only `libiberty` allocation, `cgen/bitset.h`, and `string.h`.
- Integration role: used by CGEN CPU descriptor selection and ISA matching, especially in generated disassembler frontends.
- Risks: no bounds checks on `bit_num` against allocated length; `cgen_bitset_contains(NULL, ...)` returns true as “no restrictions,” which is convenient but easy to misuse semantically.
- Study notes: semantics are intentionally minimal and allocation-owning; callers are responsible for lifecycle and for treating `NULL` masks as wildcard sets.

## `sources/binutils-gdb/opcodes/cgen-dis.c`
- Purpose: generic CGEN disassembler-side hash-table support that indexes instructions by encoded base bits instead of mnemonics.
- Important symbols: `count_decodable_bits` counts mask population; `add_insn_to_hash_chain` keeps per-bucket lists sorted by decreasing specificity; `build_dis_hash_table` populates tables from built-in and runtime-added instructions; `cgen_dis_lookup_insn` performs lazy initialization and bucket lookup.
- Configuration model: target supplies `dis_hash_p`/`dis_hash`; both raw buffer bytes and base instruction value are prepared because targets may hash on either; runtime-added instructions are merged with built-ins.
- Dependencies: uses `opcode/cgen.h`, BFD bit packing (`bfd_put_bits`), and libiberty allocation.
- Integration role: paired with `cgen-dis.in`; generated target disassemblers use these hash buckets to get plausible candidate instructions before calling extraction logic.
- Risks: correctness depends on `CGEN_INSN_BASE_MASK` quality and on specificity ordering, since overlapping encodings are disambiguated by “more decodable bits first”; hash population is descriptor-local and lazy.
- Study notes: this file is the disassembler analogue of `cgen-asm.c`, but it adds specificity sorting, which is important for instruction subsets/special cases.

## `sources/binutils-gdb/opcodes/cgen-dis.in`
- Purpose: machine-generated template for target-specific CGEN disassemblers, including default operand printers, memory fetch, candidate matching, extraction, and CPU-descriptor caching.
- Important symbols: `print_normal`, `print_address`, `print_keyword`, and `print_insn_normal` are default emitters; `read_insn` fills `CGEN_EXTRACT_INFO`; `print_insn` matches a buffer against hashed candidates and invokes target extract/print hooks; `default_print_insn` reads the base/minimum instruction bytes; `print_insn_@arch@` manages `CGEN_CPU_DESC` caching by ISA/mach/endian and dispatches to `CGEN_PRINT_INSN`.
- Configuration model: uses many target hooks/macros such as `@arch@_cgen_cpu_open`, `@arch@_cgen_init_dis`, `CGEN_DIS_LOOKUP_INSN`, `CGEN_EXTRACT_FN`, `CGEN_PRINT_FN`, and optional `CGEN_COMPUTE_MACH`/`CGEN_COMPUTE_ISA`.
- Dependencies: generic CGEN descriptors/opcodes, `disassemble_info`, BFD architecture lookup, libiberty, and `UNKNOWN_INSN_MSG`.
- Integration role: this is the generic target entrypoint skeleton that concrete CGEN architectures instantiate; it handles descriptor reuse across calls and architecture/machine selection from `disassemble_info`.
- Risks: uses static caches (`cd_list`, `cd`, previous ISA/mach/endian), so reuse is process-global and not thread-safe; fallback for unknown instructions returns `default_insn_bitsize / 8`, which can hide decode ambiguity.
- Study notes: two-stage decode is key: hash/basemask prefilter first, then target extraction returns final bit length; the code also distinguishes data endianness from instruction endianness via `info->endian` vs `info->endian_code`.

## `sources/binutils-gdb/opcodes/cgen-ibld.in`
- Purpose: machine-generated template for target-specific instruction insertion/extraction, shared by CGEN assemblers and disassemblers.
- Important symbols: `insert_normal` validates/sign-extends and writes operand fields; `insert_insn_normal` seeds the base opcode then walks syntax operands calling `cd->insert_operand`; `extract_normal` reads a field from an instruction value or cached bytes and applies sign extension; `extract_insn_normal` walks syntax operands calling `cd->extract_operand`; helper paths differ for `CGEN_INT_INSN_P` vs byte-buffer encodings.
- Configuration model: parameterized by target headers/macros and by descriptor properties like `base_insn_bitsize`, `min_insn_bitsize`, `insn_endian`, and `CGEN_INSN_LSB0_P`.
- Dependencies: generic CGEN descriptor/opcode/bits helpers, `dis-asm.h`, BFD, and target-generated headers.
- Integration role: this is the core field pack/unpack engine underlying generated assemblers/disassemblers; target-specific operand handlers plug into these generic bit operations.
- Risks: several bit-mask expressions assume `length > 0` and word sizes that fit `unsigned long`; behavior for oversized word lengths aborts; range checks have nuanced signed/unsigned special cases, especially for hosts wider than 32 bits.
- Study notes: the template cleanly separates syntax traversal from bitfield mechanics; `CGEN_INT_INSN_P` is a major build-time fork that changes whether instructions are manipulated as host integers or target-endian byte arrays.
