## `sources/binutils-gdb/opcodes/m32r-asm.c`
Purpose: generated M32R assembler-side parser for CGEN. It turns assembly text into `CGEN_FIELDS`, then hands those fields to the insertion layer.

Important symbols/configuration: `parse_hash`, `parse_hi16`, `parse_slo16`, and `parse_ulo16` implement M32R-specific operand syntax such as `#`, `high(...)`, `shigh(...)`, `low(...)`, and `sda(...)`. `m32r_cgen_parse_operand` is the central operand switch. `m32r_cgen_build_insn_regex` builds mnemonic/syntax regexes used as a lexical prefilter. `parse_insn_normal` walks the syntax string, and `m32r_cgen_assemble_insn` does lookup, parse, insert, and error selection.

Dependencies: generic CGEN parsing helpers (`cgen_parse_keyword`, `cgen_parse_address`, signed/unsigned integer parsing), BFD relocation enums like `BFD_RELOC_M32R_HI16_ULO`, keyword tables from `m32r-desc.c`, regex support, and insertion handlers from `m32r-ibld.c`.

Integration role: this is the assembler front door after opcode tables are initialized by `m32r_cgen_init_asm`. It relies on hash/regex filtering from the opcode tables, fills `CGEN_FIELDS`, and delegates encoding to `CGEN_INSERT_FN`.

Risks: parsing logic is duplicated across generated tables and switches, so enum/table drift would be fatal. `parse_insn_normal` assumes mnemonic-first syntax and mostly GAS-like whitespace behavior. Several error paths use static buffers, so they are not thread-safe. High/low relocation helpers only rewrite literal numeric results; symbolic relocations stay deferred.

Study notes: the PC-relative and relocation-aware behavior is not in this file; this file mostly recognizes syntax and queues address parsing. The Turkish-locale-safe mnemonic regex logic is deliberate: it emits explicit `[aA]`-style classes instead of using case-insensitive regex flags.

## `sources/binutils-gdb/opcodes/m32r-desc.c`
Purpose: generated architecture descriptor for M32R. It defines machine/ISA metadata, register keyword tables, hardware/ifield/operand/instruction tables, and CPU descriptor construction/destruction.

Important symbols/configuration: attribute tables (`m32r_cgen_*_attr_table`), keyword tables for GPRs/control registers/accumulators, `m32r_cgen_hw_table`, `m32r_cgen_ifld_table`, `m32r_cgen_operand_table`, and the large `m32r_cgen_insn_table`. Runtime entry points are `m32r_cgen_cpu_open`, `m32r_cgen_cpu_open_1`, `m32r_cgen_cpu_close`, and `m32r_cgen_rebuild_tables`.

Dependencies: CGEN core types and bitsets, `xmalloc`, error reporting via `opcodes_error_handler`, and consumers in asm/disassembler/builder code that expect these tables.

Integration role: this is the shared static data model for the whole M32R CGEN stack. `cpu_open` selects mach/isa/endian, computes instruction-size properties, filters hardware and operand tables by mach bits, and allocates instruction entries used later by `m32r-opc.c`, `m32r-asm.c`, and `m32r-dis.c`.

Risks: the code intentionally keeps all instructions in the instruction table even when mach/isa filtering would exclude some, to preserve better diagnostics; that means unsupported instructions may still interact with filtered operand/hardware tables. Global one-time init and heap-backed tables imply process-global state and manual lifetime management.

Study notes: this file is the best map of variant support. It shows which features are base M32R vs `m32rx`/`m32r2`, and it exposes instruction attrs like `COND-CTI`, `RELAXED`, `SPECIAL`, and pipeline classes.

## `sources/binutils-gdb/opcodes/m32r-desc.h`
Purpose: generated public descriptor header for the M32R CGEN target. It publishes architecture constants, enum spaces, attribute accessors, and type IDs used by all other generated M32R files.

Important symbols/configuration: `CGEN_ARCH`, `HAVE_CPU_M32RBF/HAVE_CPU_M32RXF/HAVE_CPU_M32R2F`, `CGEN_MIN_INSN_SIZE`, `CGEN_MAX_INSN_SIZE`, `CGEN_INT_INSN_P`, `CGEN_MNEMONIC_OPERANDS`, enum sets for mach/isa/pipeline, operand/hardware/ifield enums, and attribute accessor macros like `CGEN_ATTR_CGEN_OPERAND_RELOC_VALUE`.

Dependencies: `opcode/cgen.h` is included after these enums/macros so CGEN core types see the target-specific definitions.

Integration role: this header is the ABI contract between the generated data tables and the generated algorithms. Switch statements in asm/dis/ibld use these enum ordinals directly, so the header anchors their shared numbering.

Risks: enum order is semantic, not cosmetic. Any mismatch between this header and generated table initializers would break indexing. `CGEN_INT_INSN_P=1` drives encoding/extraction strategy elsewhere, so changing it would ripple through the whole target.

Study notes: this file tells you the global constraints quickly: M32R instructions are 2 to 4 bytes, mnemonic operands are enabled, and operand/hardware attributes are encoded as boolean/nonboolean bitfields.

## `sources/binutils-gdb/opcodes/m32r-dis.c`
Purpose: generated M32R disassembler front-end and printer. It decodes bytes into `CGEN_FIELDS` and prints syntax according to the opcode tables.

Important symbols/configuration: `my_print_insn` handles M32R’s mixed 16/32-bit and parallel-instruction layout. `m32r_cgen_print_operand` is the central operand printer switch. `print_normal`, `print_address`, and `print_keyword` implement default rendering. `print_insn` performs lookup, extract, and print. `print_insn_m32r` manages cached CPU descriptors.

Dependencies: `disassemble_info` callbacks, CGEN lookup/extract/print functions, BFD bit extraction, keyword tables from `m32r-desc.c`, and opcode/field metadata from `m32r-opc.c` and `m32r-ibld.c`.

Integration role: this is the public disassembly entry point. It opens or reuses a `CGEN_CPU_DESC`, initializes opcode/build tables, reads memory, compensates for M32R alignment/parallel encoding, extracts fields, and prints the matched syntax.

Risks: CPU descriptor caching uses static mutable state and a linked list, so it is not thread-safe and grows with new config combinations. `my_print_insn` has target-specific address/alignment rules, especially around the parallel separator and the top-bit stripping. Unknown-insn fallbacks can hide which stage failed.

Study notes: immediate formatting differs by operand kind. For example, signed immediates print with `#`, raw `hash` prints a literal `#`, and reloc/address-like operands go through `print_address_func`.

## `sources/binutils-gdb/opcodes/m32r-ibld.c`
Purpose: generated instruction builder/extractor for M32R. It is the bitfield codec that maps `CGEN_FIELDS` to binary instructions and back.

Important symbols/configuration: `insert_normal` and `extract_normal` are the generic bitfield workers. `insert_insn_normal` and `extract_insn_normal` walk instruction syntax to apply per-operand insert/extract handlers. `m32r_cgen_insert_operand` and `m32r_cgen_extract_operand` are the target-specific operand switches. The `get/set_*_operand` helpers expose `CGEN_FIELDS` values generically.

Dependencies: `m32r-desc.h`/`m32r-opc.h` enums and attrs, CGEN mode support, disassembly extract info, and target endianness/size properties from the CPU descriptor.

Integration role: assembler code uses this after parsing, and disassembler code uses it before printing. `m32r_cgen_init_ibld_table` wires these handlers into `CGEN_CPU_DESC`.

Risks: encoding rules are duplicated in switch logic instead of derived purely from tables. Range checks depend on `long` width and on signed/unsigned attribute flags. PC-relative transforms are target-specific and easy to miss: `disp8` uses word-aligned `pc & -4`, while `disp16`/`disp24` use `pc` directly. `imm1` has a visible bias transform (`value - 1` on insert, `+ 1` on extract).

Study notes: because `CGEN_INT_INSN_P` is enabled, the code mostly edits whole instruction integers and delays target byte-order conversion until needed. This file is the clearest place to study actual encoded bit positions and relocation arithmetic.

## `sources/binutils-gdb/opcodes/m32r-opc.c`
Purpose: generated opcode/syntax database plus hash-table setup for M32R instructions and macro-alias instructions.

Important symbols/configuration: `m32r_cgen_dis_hash` is the custom disassembler hash for M32R encodings. `ifmt_*` objects define instruction formats and masks. `m32r_cgen_insn_opcode_table` stores syntax plus base opcode values for real instructions. `m32r_cgen_macro_insn_table` and `m32r_cgen_macro_insn_opcode_table` do the same for aliases/macros. `m32r_cgen_init_opcode_table` binds everything into the CPU descriptor and builds regexes.

Dependencies: field table from `m32r-desc.c`, hash/regex consumers in assembler/disassembler, and `xmalloc` for macro instruction allocation.

Integration role: this file connects the abstract instruction metadata from `m32r-desc.c` to concrete syntax strings and base encodings. It is the source of truth for assembler matching and disassembler lookup buckets.

Risks: aliases and real instructions are separate tables, so syntax/encoding changes must stay synchronized. `NO-DIS` aliases are filtered from the disassembler hash, which is intentional but can affect round-trip expectations. The custom dis-hash logic is target-specific and sensitive to 16-bit vs 32-bit opcode layout.

Study notes: the macro table is where relaxable branch aliases and alternate memory syntaxes live. If you need to understand why `bc` or `ldi` has multiple assembly spellings/expansions, this is the starting point.

## `sources/binutils-gdb/opcodes/m32r-opc.h`
Purpose: generated opcode-side header for M32R. It publishes the instruction enum, disassembly hash override, and `struct cgen_fields`.

Important symbols/configuration: `CGEN_DIS_HASH` is redirected to `m32r_cgen_dis_hash`, `CGEN_INSN_TYPE` enumerates every real instruction, `MAX_INSNS` sizes opcode/opinst tables, and `struct cgen_fields` holds all parsed/extracted operand state.

Dependencies: used by asm/dis/ibld/opinst code, with the hash function implemented in `m32r-opc.c`.

Integration role: this is the shared field-layout contract. Every generated switch in the target reads or writes members like `f_r1`, `f_simm16`, `f_disp24`, and `f_accd`.

Risks: all fields are stored as `long`, so sign/width discipline is pushed into surrounding code. The empty `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT` hooks mean there is no target-local initialization here; consumers must rely on the other init functions.

Study notes: `struct cgen_fields` is logical, not physical. Several logical operands reuse the same storage members (`dr`/`src1` use `f_r1`, `sr`/`src2` use `f_r2`), which explains some repetition in builder/printer switches.

## `sources/binutils-gdb/opcodes/m32r-opinst.c`
Purpose: generated semantic operand-instance table for M32R instructions. It describes what each instruction reads and writes at a semantic level.

Important symbols/configuration: many `sfmt_*_ops` arrays of `CGEN_OPINST`, the master `m32r_cgen_opinst_table`, and `m32r_cgen_init_opinst_table`. Entries classify operands as `INPUT`, `OUTPUT`, conditional references, implicit registers, memory accesses, and machine modes.

Dependencies: CGEN semantic mode/hardware enums plus M32R operand/type enums from the descriptor headers.

Integration role: this metadata is separate from encoding. It is useful for simulators, semantic analysis, or tools that want operand dependency information without re-decoding instruction semantics manually.

Risks: semantic tables can drift from encoding/printing tables without causing immediate assembler failures. There are many implicit pseudo-operands such as `h_gr_SI_14`, `h_memory_*`, `h_lock_BI`, and `condbit`; consumers must understand CGEN’s naming conventions to use them correctly.

Study notes: this file is especially useful for side-effect analysis. It makes link-register writes on branches, accumulator bank usage, lock/unlock behavior, and condition-bit producer/consumer relationships explicit.

## `sources/binutils-gdb/opcodes/m68hc11-dis.c`
Purpose: hand-written disassembler for Motorola 68HC11, 68HC12, S12X, and XGATE. Unlike the M32R files, this is not CGEN-generated.

Important symbols/configuration: `read_memory`, `print_indexed_operand`, `print_insn`, and the four public wrappers (`print_insn_m68hc11`, `print_insn_m68hc12`, `print_insn_m9s12x`, `print_insn_m9s12xg`). Register name tables and page-mask macros drive architecture-specific decode rules.

Dependencies: opcode metadata from `opcode/m68hc11.h` and the standard `disassemble_info` callback interface.

Integration role: target-specific decoder that manually walks opcode tables, page prefixes, aliases, indexed-addressing bytes, relative branches, banked HC12 addresses, and XGATE-specific encodings.

Risks: decode flow is heavily stateful (`pos`, `offset`, `format`, page flags) and full of architecture/version special cases. `print_indexed_operand` encodes a large amount of mode grammar directly. MOV and banked-address handling have bespoke offset adjustments that are easy to regress.

Study notes: this file is the opposite of the CGEN M32R stack: policy and syntax live in hand-written control flow, not generated tables. If modifying it, study the HC12 indexed-byte decoder and the MOV source/destination offset comments first; those are the densest correctness hotspots.
