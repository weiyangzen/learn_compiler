## `sources/binutils-gdb/opcodes/or1k-opc.c`
Purpose: machine-generated OpenRISC 1000 opcode metadata and init glue for CGEN-based assembly/disassembly. It defines instruction bitfield formats (`CGEN_IFMT`), the main opcode table (`or1k_cgen_insn_opcode_table`), hash hooks, and `or1k_cgen_init_opcode_table`.

Important symbols/configuration: `or1k_cgen_insn_supported` gates instructions by `CGEN_INSN_MACH`; `CGEN_DIS_HASH`/`CGEN_ASM_HASH` support mnemonic/opcode lookup; `MAX_INSNS`-sized opcode table enumerates OR1K integer, memory, MAC, custom, and floating-point forms. The macro-insn tables are present but empty here.

Dependencies: CGEN core types/macros from `or1k-desc.h`, `or1k-opc.h`, and libiberty `xmalloc`; regex construction comes from `or1k_cgen_build_insn_regex`.

Integration role: this is the central decode/print/parse table the OR1K assembler/disassembler plugs into via `CGEN_CPU_DESC`. Other OR1K files populate field tables and instruction bases; this file wires opcode records into the CPU descriptor.

Risks: generated data must stay in sync with `or1k-desc` field/operand numbering; `or1k_cgen_init_opcode_table` allocates macro entries even though the macro table is empty, and relies on the surrounding CGEN init lifecycle to own/free that memory.

Study notes: most instruction variants reuse a small set of formats with different fixed opcode words; the disassembler hash is based on the high 6 bits (overridden in the header), not the default first byte.

## `sources/binutils-gdb/opcodes/or1k-opc.h`
Purpose: machine-generated OR1K opcode header shared by CGEN-generated assembler/disassembler code. It declares instruction IDs, field storage, and OR1K-specific hash policy.

Important symbols/configuration: `CGEN_DIS_HASH(buffer, value) ((value >> 26) & 0xff)` makes disassembly bucket by top opcode bits; `CGEN_VALIDATE_INSN_SUPPORTED` enables machine applicability checks; `CGEN_INSN_TYPE` enumerates every visible OR1K instruction; `MAX_INSNS` is derived from the last enum entry. `struct cgen_fields` stores extracted/inserted instruction fields including split immediates and D32 FP register encodings.

Dependencies: requires CGEN core declarations (`CGEN_CPU_DESC`, `CGEN_INSN`) from included OR1K/CGEN headers upstream.

Integration role: consumers use the enum indices and `struct cgen_fields` layout to align opcode tables, operand extraction, and semantic operand instance tables across generated OR1K sources.

Risks: because field storage uses `long`, host-width assumptions matter; any generator change in field order or enum order must propagate consistently across all generated OR1K files.

Study notes: the `CGEN_INIT_*` macros are empty here, so OR1K does not need target-specific parse/insert/extract/print preinitialization in this generated layer.

## `sources/binutils-gdb/opcodes/or1k-opinst.c`
Purpose: machine-generated semantic operand-instance table for OR1K. It describes, per instruction format, which architectural resources are read/written and with what CGEN hardware/mode metadata.

Important symbols/configuration: each `sfmt_*_ops` array is a sequence of `CGEN_OPINST` entries marked `INPUT`, `OUTPUT`, `COND_REF`, `END`. Examples include branch dependence on `pc` and `sys_sr_f`, overflow/carry flag traffic for arithmetic, atomic reservation/address handling for `l.lwa`/`l.swa`, and FP mode/register usage for `lf.*`.

Dependencies: `or1k-desc.h` for hardware IDs (`HW_H_*`) and operand IDs, `or1k-opc.h` for `MAX_INSNS`.

Integration role: `or1k_cgen_init_opinst_table` assigns `insns[i].opinst`, enabling simulators/analysis layers to reason about dataflow and side effects beyond plain opcode matching.

Risks: the table is index-coupled to `CGEN_INSN_TYPE`; any mismatch with `or1k-opc.h`/`or1k-opc.c` would silently attach wrong semantics. Many semantic names are stringly encoded CGEN-generated helpers, so debugging requires generator context.

Study notes: this file is where architectural meaning becomes visible: flag-setting behavior, MAC accumulator usage, conditional writes, and FP rounding-mode dependencies are explicit here even when opcode encodings are not.

## `sources/binutils-gdb/opcodes/pdp11-dis.c`
Purpose: hand-written PDP-11 disassembler implementation that reads memory, decodes addressing modes, formats operands, and prints one instruction.

Important symbols/configuration: `read_word` reads 16-bit little-endian words; `print_operand` implements PDP-11 addressing modes 0-7, including PC-relative/immediate special cases and jump-marking via `JUMP`; `print_foperand` treats mode 0 as floating register syntax; `print_insn_pdp11` scans `pdp11_opcodes` and dispatches by `PDP11_OPCODE_*` type.

Dependencies: `disassemble_info` callbacks from `disassemble.h`; opcode/type tables from `opcode/pdp11.h`; the concrete opcode table is supplied by `pdp11-opc.c`.

Integration role: this is the runtime decoder/pretty-printer for PDP-11 instructions in GNU opcodes/objdump, with instruction length determined by operand extension words consumed during printing.

Risks: opcode matching is a linear scan over the full table for every instruction; correctness depends on table order and the final catch-all illegal entry. Address calculations use compact shift/sign-extension formulas that are easy to misread when auditing branch behavior.

Study notes: PC-relative addressing is handled inside operand decoding, not as a separate instruction class; some operand formatting decisions depend on mnemonic text comparisons (`"jmp"`, `"jsr"`), which is simple but couples behavior to table names.

## `sources/binutils-gdb/opcodes/pdp11-opc.c`
Purpose: static PDP-11 opcode and alias tables used by the assembler/disassembler.

Important symbols/configuration: `pdp11_opcodes[]` stores mnemonic, opcode pattern, mask, operand-shape type, ISA subset tag, and a catch-all illegal entry at the end. `pdp11_aliases[]` defines alternate spellings such as `bhis`/`blo` and floating `xxxd` names. `pdp11_num_opcodes` and `pdp11_num_aliases` are exported counts.

Dependencies: `opcode/pdp11.h` defines `struct pdp11_opcode`, `PDP11_OPCODE_*`, and ISA subset constants like `PDP11_BASIC`, `PDP11_FPP`, `PDP11_CIS`.

Integration role: `pdp11-dis.c` relies on this table order for first-match decode. The alias table is likely used by assembler-side consumers, but only its definition is visible here.

Risks: table ordering is semantic because decode is first-match; commented-out illegal ranges show some gaps are intentionally left implicit. The disassembler’s illegal fallback also depends on the final zero-mask entry remaining last.

Study notes: instruction-family coverage spans base PDP-11, EIS/FIS/FPP/CIS, microcode-specific opcodes, and synonym mnemonics; operand shape classification is compact and drives nearly all disassembly behavior.

## `sources/binutils-gdb/opcodes/pj-dis.c`
Purpose: picoJava bytecode disassembler. It reads opcodes/operands from memory and prints mnemonic plus decoded operands, including variable-length switch instructions.

Important symbols/configuration: `pj_opc_info[512]` supplies opcode metadata; `get_int` reads 32-bit big-endian values; opcode `0xff` is an escape prefix selecting extended entries via `opcode + byte_2`; `tableswitch` and `lookupswitch` handle JVM-style 4-byte alignment and PC-relative branch tables; generic operand decoding uses `ASIZE`, `UNS`, and `PCREL` macros from `opcode/pj.h`.

Dependencies: `disassemble_info` callbacks, `libiberty` array helpers/macros, and the opcode table from `pj-opc.c`.

Integration role: runtime printer for picoJava opcodes in GNU opcodes, with instruction size mostly coming from table metadata except for switch instructions, which compute dynamic length from payload structure.

Risks: `get_int` assembles `*iptr` even if `read_memory_func` reports failure, so it may read uninitialized local bytes before the caller checks `status`. The decoder also special-cases mnemonics by string comparison (`"tableswitch"`, `"lookupswitch"`), making correctness depend on exact table names.

Study notes: this is essentially a JVM-bytecode disassembler with a 0xff extended namespace; most instruction semantics are table-driven, but switches are hard-coded because their layout is data-dependent.

## `sources/binutils-gdb/opcodes/pj-opc.c`
Purpose: static picoJava opcode metadata table covering base and `0xff`-extended opcodes.

Important symbols/configuration: `pj_opc_info[512]` entries encode opcode byte, optional secondary byte, instruction length, two operand descriptors, and mnemonic. Operand descriptor kinds visible here include signed/unsigned immediates and PC-relative offsets (`O_8`, `O_16`, `O_U8`, `O_U16`, `O_R16`, `O_R32`, `O_N`).

Dependencies: `opcode/pj.h` defines `pj_opc_info_t` and operand encoding macros used by `pj-dis.c`.

Integration role: the disassembler indexes directly by primary opcode, or by `0xff + second_byte` for extended instructions. Length and operand metadata drive generic operand decoding, while a few names trigger specialized switch decoding.

Risks: correctness is highly table-dependent; typoed mnemonics are user-visible and may affect special-case handling. There is at least one visible mnemonic typo, `invokevirtiual_quick_w`, which would print as-is. Numerous `"bad_*"` placeholders indicate reserved/invalid space rather than implemented decoding.

Study notes: the table mixes standard JVM bytecodes with picoJava-specific quick/privileged/cache operations. Extended opcodes are densely enumerated, but many slots intentionally remain `"bad"`.

## `sources/binutils-gdb/opcodes/po/POTFILES.in`
Purpose: gettext source manifest for the `opcodes` subtree. It lists files whose translatable strings should be scanned into message catalogs.

Important symbols/configuration: plain path list only; includes many disassembler/opcode sources, notably the files in this work item such as `or1k-opc.c`, `pdp11-dis.c`, `pj-dis.c`, `ppc-dis.c`.

Dependencies: consumed by GNU gettext tooling rather than by the opcode runtime.

Integration role: governs localization coverage for diagnostics/help text in the opcodes library. If a file with `_()` strings is missing here, those strings will not be extracted.

Risks: manual drift is the main issue; generated or newly added sources with translatable strings can be omitted silently. This file also includes headers in some cases, so consistency matters across build tooling.

Study notes: this is build/i18n metadata, not executable code, but it is relevant for disassembler option/help string translation.

## `sources/binutils-gdb/opcodes/ppc-dis.c`
Purpose: large hand-written PowerPC/POWER disassembler supporting multiple dialects, endian modes, VLE/LSP/SPE2/prefixed encodings, styled output, and disassembler option parsing.

Important symbols/configuration: `struct dis_private` caches parsed dialect and `.got`/`.plt` section buffers; `ppc_opts[]` maps `-m`/`-M` option strings to `ppc_cpu_t` flag sets and sticky feature bits; `ppc_parse_cpu`, `ppc_parse_option`, and `powerpc_init_dialect` build the active dialect from `info->mach` plus user options. Several lazy-built index arrays (`powerpc_opcd_indices`, `prefix_opcd_indices`, `vle_opcd_indices`, `lsp_opcd_indices`, `spe2_opcd_indices`) accelerate opcode lookup. Decode paths are split across `lookup_powerpc`, `lookup_prefix`, `lookup_vle`, `lookup_lsp`, and `lookup_spe2`. `print_insn_powerpc` reads bytes, selects the correct table, extracts operands, prints styled registers/immediates/addresses, and annotates some PC-relative `pld` references with `.got`/`.plt` symbol info.

Dependencies: BFD/ELF (`elf-bfd.h`, `elf/ppc.h`), `disassemble.h`, i18n via `opintl.h`, opcode tables/operands from `opcode/ppc.h`, and libiberty allocation helpers.

Integration role: this is the central PowerPC disassembly engine used by big-endian and little-endian entry points, with setup/teardown via `disassemble_init_powerpc` and `disassemble_free_powerpc`. It bridges raw instruction tables, ELF section metadata, relocations, and the generic disassembler callback interface.

Risks: static lazy initialization of opcode index arrays and option metadata is not synchronized, so concurrent first-time use would be racy. `disassemble_free_powerpc` frees cached section buffers but does not visibly free the `private_data` struct allocated by `calloc`, suggesting a leak unless external code reclaims it. Decode correctness also depends on nuanced dialect flags and table ordering.

Study notes: this file is both decoder and policy layer. The visible design pattern is: derive dialect, narrow search with precomputed opcode segments, validate operand extractors, then print operands according to per-operand flags. The optional-operand suppression logic and PC-relative annotation path are worth studying if you need to understand PowerPC output differences across modes.
