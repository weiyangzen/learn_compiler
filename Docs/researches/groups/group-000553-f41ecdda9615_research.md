## `sources/binutils-gdb/opcodes/ip2k-desc.c`
- Machine-generated CGEN descriptor implementation for the IP2K target. It materializes the architecture metadata that libopcodes/GDB use to open a CPU description, select mach/ISA variants, and build hardware/operand/instruction tables at runtime.
- Important data tables: attribute tables (`ip2k_cgen_*_attr_table`), ISA/machine tables (`ip2k_cgen_isa_table`, `ip2k_cgen_mach_table`), register keyword table (`ip2k_cgen_opval_register_names`), hardware table, instruction-field table, operand table, and the base instruction table `ip2k_cgen_insn_table`.
- Notable configuration: IP2K is modeled as fixed 16-bit instructions; machines are `ip2022` and `ip2022ext`; operands like `addr16cjp`, `fr`, `lit8`, `reti3` are wired to specific bitfields. Several instruction attributes matter to control-flow tooling, especially `UNCOND_CTI`, `SKIP_CTI`, and `EXT_SKIP_INSN`.
- Integration role: `ip2k_cgen_cpu_open` allocates `CGEN_CPU_TABLE`, resolves mach names through BFD names, enforces explicit endianness, rebuilds the selected tables, and returns a descriptor consumed by assembler/disassembler code. `ip2k_cgen_cpu_close` frees generated regexes and table storage.
- Risks/study notes: instruction filtering is intentionally deferred, so `build_insn_table` includes all instructions and later code must enforce mach support; several register keywords share numeric values (for example capture/compare aliases), so name round-trips are not unique; error handling is hard `abort()` on bad open arguments or missing endianness, which is acceptable for internal tool plumbing but unforgiving.

## `sources/binutils-gdb/opcodes/ip2k-desc.h`
- Generated public descriptor header for the IP2K backend. It defines the architectural constants, enums, attribute accessors, and types that the rest of the generated IP2K files compile against.
- Important symbols: `CGEN_ARCH ip2k`, `CGEN_MIN_INSN_SIZE`/`MAX_INSN_SIZE` = 2, `CGEN_INT_INSN_P = 1`, instruction/operand/ifield/hardware enums, and `REGISTER_NAMES`, which gives symbolic identities for special registers and memory-mapped control registers.
- Configuration encoded here: instructions are LSB0 bit-numbered, mnemonics may contain operand syntax (`CGEN_MNEMONIC_OPERANDS`), and the target exposes one ISA (`ISA_IP2K`) with multiple machines. Attribute enums define what later code can test, including address semantics and control-transfer flags.
- Dependencies: it includes `opcode/cgen.h` after defining target-specific enum space and macros, which lets generic CGEN helpers specialize on these declarations.
- Risks/study notes: this header is the canonical map from symbolic operands to concrete bit positions/types, so it is the best starting point for understanding generated extractor/printer switches; several enum entries intentionally alias the same numeric register value, which can make reverse lookup ambiguous.

## `sources/binutils-gdb/opcodes/ip2k-dis.c`
- Machine-generated disassembler front-end for IP2K. It turns instruction bytes into printed assembly by combining generic CGEN decode flow with a few IP2K-specific operand printers.
- Important symbols: custom printers `print_fr`, `print_dollarhex_*`, `ip2k_cgen_print_operand`, `ip2k_cgen_init_dis`, and the exported entry point `print_insn_ip2k`.
- IP2K-specific behavior: `print_fr` decodes register/implied-address forms, printing `"(IP)"`, `"(DP)"`, or `"(SP)"` for encoded indirect modes before falling back to keyword register names or a raw `$xx` literal. Address-like operands are post-processed so `loadh`, `loadl`, `page`, and call/jump operands disassemble into assembler-friendly absolute forms.
- Integration role: `print_insn_ip2k` caches `CGEN_CPU_DESC` objects per ISA/mach/endian, initializes opcode and extraction tables, reads bytes through `disassemble_info`, hashes candidate instructions, extracts fields, and prints syntax via `print_insn_normal`.
- Risks/study notes: unknown instructions print `*unknown*`; the cache key ignores `insn_endian` even though the struct stores it, and the linked-list node never records `insn_endian`, so a caller that changes instruction endianness independently of data endianness could reuse the wrong descriptor.

## `sources/binutils-gdb/opcodes/ip2k-ibld.c`
- Generated instruction builder/extractor for IP2K. This is the low-level bit-manipulation layer shared by assembler-side encoding and disassembler-side field extraction.
- Core symbols: generic helpers `insert_normal`, `extract_normal`, `insert_insn_normal`, `extract_insn_normal`, plus target dispatchers `ip2k_cgen_insert_operand`, `ip2k_cgen_extract_operand`, `ip2k_cgen_get_*_operand`, `ip2k_cgen_set_*_operand`, and `ip2k_cgen_init_ibld_table`.
- Configuration: because `CGEN_INT_INSN_P` is set, the primary path packs/extracts fields from integral instruction values rather than byte arrays. Bit placement follows the LSB0 numbering rules from the descriptor header.
- Integration role: assembler code uses this layer to validate ranges and insert fields into opcodes; disassembler code uses the same metadata to recover `CGEN_FIELDS` from raw instruction words. The init hook plugs these handlers into `CGEN_CPU_DESC`.
- Risks/study notes: several conceptual operands reuse the same physical field (`addr16h`, `addr16l`, and `lit8` all share `f_imm8`), so meaning comes from the instruction opcode plus printer; semantic-only operands (`pabits`, `zbit`, `cbit`, `dcbit`) are no-ops in insert/extract and always report zero through getter helpers.

## `sources/binutils-gdb/opcodes/ip2k-opc.c`
- Generated opcode/macro table implementation for IP2K. It binds textual syntax, iformats, base opcode values, hashing policy, and alias macro metadata into the CGEN runtime.
- Important symbols: custom mnemonic hash `ip2k_asm_hash`, support filter `ip2k_cgen_insn_supported`, instruction format descriptors (`ifmt_*`), opcode tables (`ip2k_cgen_insn_opcode_table`, `ip2k_cgen_macro_insn_opcode_table`), and `ip2k_cgen_init_opcode_table`.
- Instruction-model highlights: many encodings share the same 16-bit base format with different opcode constants; aliases/macros include `sc`, `snc`, `sz`, `snz`, `skip`, and `skipb`. The disassembly hash is intentionally coarse and keyed from the top three bits because upper-byte variable bits make the default hash unsuitable.
- Integration role: `ip2k_cgen_init_opcode_table` attaches regexes and opcode records to both real instructions and macro instructions, then installs assembler/disassembler hash functions into `CGEN_CPU_DESC`.
- Risks/study notes: alias and real instructions often share printed mnemonics while differing in internal names, so tracing behavior usually requires checking both the descriptor table and opcode table; two visible `skip` macro opcode entries with different internal names reflect assembler aliases rather than distinct printed mnemonics.

## `sources/binutils-gdb/opcodes/ip2k-opc.h`
- Generated opcode header for IP2K. It exposes assembler/disassembler configuration knobs, instruction numbering, and the `cgen_fields` layout used by parser/extractor code.
- Important symbols: `CGEN_VALIDATE_INSN_SUPPORTED`, `CGEN_VERBOSE_ASSEMBLER_ERRORS`, custom `CGEN_DIS_HASH_SIZE`/`CGEN_DIS_HASH`, `CGEN_ASM_HASH`, `CGEN_INSN_TYPE`, `MAX_INSNS`, and `struct cgen_fields`.
- Configuration: instruction decode is support-checked against selected machs; disassembly hashing is overridden to use the high three bits of the first byte; all per-instruction fields live in `struct cgen_fields`, including raw opcode subfields and semantic operands like `f_page3` and `f_reti3`.
- Dependencies: it relies on declarations from `ip2k-desc.h` and on CGEN machinery that consumes `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT` hooks.
- Risks/study notes: `MAX_INSNS` is derived from the last enum entry, so adding instructions in generator input changes ABI-like table sizes; the field struct is intentionally generic and includes entries never used together, so it should be read as a scratch record rather than a semantic AST.

## `sources/binutils-gdb/opcodes/iq2000-asm.c`
- Generated assembler front-end for IQ2000/IQ10. It parses textual instructions into `CGEN_FIELDS`, validates operand forms, inserts bits, and returns the matched `CGEN_INSN`.
- Important symbols: `iq2000_cgen_insn_supported`, operand helpers `parse_mimm`, `parse_imm`, `parse_jtargq10`, `parse_hi16`, `parse_lo16`, `parse_mlo16`, operand dispatcher `iq2000_cgen_parse_operand`, regex builder `iq2000_cgen_build_insn_regex`, parser `parse_insn_normal`, and entry point `iq2000_cgen_assemble_insn`.
- Key parsing behavior: it explicitly rejects register-looking tokens where immediates are expected, supports `%hi(...)`, `%uhi(...)`, `%lo(...)`, and negated `%lo(...)`, and threads BFD relocation kinds like `BFD_RELOC_HI16`, `BFD_RELOC_LO16`, and `BFD_RELOC_IQ2000_OFFSET_21` through `cgen_parse_address`.
- Integration role: this file sits between raw assembly text and the bit-builder in `iq2000-ibld.c`/opcode tables. It uses CGEN hash lists plus regex prefiltering to narrow candidate instructions before full parse/insert.
- Risks/study notes: parsing assumes mnemonic-first syntax and leans on GAS-like whitespace normalization; regex matching is case-insensitive only in an explicit C-locale-safe way, not via locale-sensitive regex flags; verbose error reporting prefers insert-time range errors, which is useful when two syntactically similar candidates compete.

## `sources/binutils-gdb/opcodes/iq2000-desc.c`
- Generated runtime descriptor implementation for IQ2000/IQ10. It instantiates the full machine/ISA metadata, operand and field tables, keyword registers, and the large instruction base table used by assembler/disassembler code.
- Important symbols: keyword table `iq2000_cgen_opval_gr_names`, hardware/ifield/operand tables, multi-ifield definitions (`IQ2000_F_RD_RS_MULTI_IFIELD`, etc.), the large `iq2000_cgen_insn_table`, and CPU lifecycle functions `iq2000_cgen_cpu_open` / `iq2000_cgen_cpu_close`.
- Configuration highlights: one 32-bit ISA with two machine variants (`iq2000`, `iq10`), extensive instruction attributes for delay slots, yield instructions, even-register constraints, and register-usage hints. Virtual operands such as `rd-rs` and `rt-rs` are modeled as multi-ifields spanning multiple physical fields.
- Integration role: the descriptor drives later opcode, assembler, and disassembler logic by selecting hardware and operand subsets for the chosen mach while exposing all instruction bases for later support checks.
- Risks/study notes: as in IP2K, instruction selection is intentionally not filtered during `build_insn_table`, so unsupported instructions still exist in the table and must be screened later; aliases are pervasive (`NO_DIS|ALIAS` helper forms alongside canonical forms), making it important to distinguish textual convenience from real encodings.

## `sources/binutils-gdb/opcodes/iq2000-desc.h`
- Generated public descriptor header for IQ2000/IQ10. It defines the architectural universe: register names, opcode/function enums, machine/ISA enums, field layouts, operand types, instruction attributes, and hardware classes.
- Important symbols: `GR_NAMES`, primary opcode enums (`OPCODES`, `Q10_OPCODES`), sub-opcode enums (`REGIMM_FUNCTIONS`, `FUNCTIONS`, `COP_*` families), `CGEN_MIN_INSN_SIZE`/`MAX_INSN_SIZE` = 4, and the operand/ifield/hardware/instruction enum spaces.
- Configuration encoded here: 32-bit fixed-width instructions, LSB0 bit numbering, mnemonic operands enabled, and attribute flags rich enough to represent IQ10-specific execution semantics such as `YIELD_INSN`, `LOAD_DELAY`, and `EVEN_REG_NUM`.
- Dependencies: it defines target-specific macro space before including `opcode/cgen.h`, then exports the generated tables and register-keyword object for the rest of libopcodes.
- Risks/study notes: this header is the best map for understanding how IQ2000 and IQ10 diverge at the encoding level; large enum families collapse architectural documentation into code, but some names intentionally alias the same numeric values, especially register synonyms (`rN` and `%N`).

## `sources/binutils-gdb/opcodes/iq2000-dis.c`
- Generated disassembler front-end for IQ2000/IQ10. It wires generic CGEN decode flow to IQ2000 operand printers and exports `print_insn_iq2000`.
- Important symbols: `iq2000_cgen_print_operand`, `iq2000_cgen_init_dis`, `print_insn_normal`, `read_insn`, `print_insn`, `default_print_insn`, and `print_insn_iq2000`.
- Operand printing is mostly generic: register operands go through the keyword table, immediates print as hex/decimal via `print_normal`, and PC-relative or absolute operands defer to `disassemble_info->print_address_func`.
- Integration role: the entry point caches per-target CPU descriptors, resolves the current BFD arch/mach, initializes opcode/extraction tables, decodes instruction words via CGEN hash lookup plus extractor callbacks, and prints the matched syntax.
- Risks/study notes: like the IP2K disassembler, the CPU-descriptor cache comparison ignores `insn_endian` even though the local state tracks it, so a caller changing only instruction endianness could reuse stale decode state; unknown instructions fall back to `*unknown*` and consume `default_insn_bitsize / 8`, which assumes the selected ISA metadata is valid.
