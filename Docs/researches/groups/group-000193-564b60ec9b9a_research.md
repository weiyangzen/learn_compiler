## `sources/binutils-gdb/gas/config/tc-ns32k.c`
Purpose: GAS backend for National Semiconductor 32k assembly. It parses ns32k-specific operand syntax, encodes instructions into an internal instruction form (`iif`), converts that into frags/fixups, and handles ns32k-specific relocation, relaxation, displacement coding, and CPU option parsing.

Important symbols/configuration:
- `addr_modeS`, `iif_entryT`, `struct int_ins_form iif`: core intermediate representation for parsed operands and whole instructions.
- `addr_mode`, `get_addr_mode`, `parse`, `encode_operand`, `convert_iif`: main pipeline from text operand to emitted bytes/fixups.
- `md_number_to_disp`: encodes ns32k Huffman-style displacements, distinct from ordinary immediates.
- `fix_new_ns32k[_exp]`, `md_apply_fix`, `md_convert_frag`, `md_estimate_size_before_relax`: target hooks for relocation/fixup/relaxation.
- `cpureg`/`mmureg` tables plus `-m32032` / `-m32532` and `--disp-size-default=<1|2|4>` control architecture register naming and default unresolved displacement size.

Dependencies:
- GAS core APIs from `as.h`: `frag_*`, `fix_new*`, `expression`, symbol/section utilities, diagnostics.
- `opcode/ns32k.h`: opcode table (`ns32k_opcodes`) and operand metadata such as `default_modec`, `default_model`, `opcode_seed`, `im_size`.
- BFD relocation enums for ns32k-specific immediate/displacement relocations.
- `bit_fix.h`-style support via included header path chain; bitfield fixups are used heavily for packed instruction fields.

Integration role:
- `md_begin` builds the opcode hash from `ns32k_opcodes`.
- `md_assemble` resets scratch storage, parses one line, then emits frags/fixups.
- Header-defined extra frag/fix fields let pcrel calculations reference opcode start, which is required because ns32k displacements are relative to instruction start, not operand location.
- `tc_gen_reloc` maps GAS fixups to BFD relocations for final object emission.

Risks:
- Parsing is destructive: functions null-terminate and rewrite operand substrings in-place (`addr_mode`, `parse`), so correctness depends on mutable scratch buffers.
- `PRIVATE_SIZE` is fixed at 256 bytes for temporary operand text; complex/default-expanded operands could stress this.
- Global mutable state (`desc`, `exprP`, `addr_modeP`, `iif`, `freeptr`) makes control flow fragile and non-reentrant.
- Relaxation and pcrel handling are subtle; the custom opcode-frag tracking exists because naive stored offsets become wrong when earlier operands relax.
- Some legacy compatibility paths (`SEQUENT_COMPATABILITY`, `bsr` hack) are specialized and easy to regress.

Study notes:
- The file is best read as a three-stage assembler: text parse -> `iif` assembly -> frag/fix emission.
- The unusual part is ns32k displacement encoding and the split between ordinary immediates, displacements, and bitfield fixups.
- `size == 0` in `iif` means relaxable/unknown displacement size; `size == 42` is a sentinel for pure bitfield patching of existing bytes.

## `sources/binutils-gdb/gas/config/tc-ns32k.h`
Purpose: target header wiring ns32k into GAS, defining target format/endianness and extending frag/fix structures with ns32k-specific metadata.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_ns32k`, default `TARGET_FORMAT "a.out-pc532-mach"`, `TARGET_BYTES_BIG_ENDIAN 0`.
- `DEF_MODEC` / `DEF_MODEL`: default addressing-mode choices, with Sequent override support.
- `TC_CONS_FIX_NEW cons_fix_new_ns32k`, `TC_GENERIC_RELAX_TABLE md_relax_table`, `TC_PCREL_ADJUST`.
- `TC_FRAG_TYPE` stores opcode frag pointer/offset and `fr_bsr`.
- `TC_FIX_TYPE` stores opcode frag pointer, bitfield fixup pointer, opcode offset, `bsr`, and `fx_im_disp`.

Dependencies:
- `bit_fix.h` for `bit_fixS`.
- GAS/write-layer macros that consume `TC_FRAG_TYPE`, `TC_FIX_TYPE`, `TC_INIT_FIX_DATA`, and accessors.

Integration role:
- Supplies the per-frag/per-fix bookkeeping that `tc-ns32k.c` uses to compute pcrel values from instruction starts after relaxation.
- Declares the target `cons` fixup hook and advertises the relax table to generic GAS logic.

Risks:
- The custom fix/frag side data is mandatory for correctness; changes in accessor semantics would break pcrel/displacement behavior.
- Default format is `a.out`; if paired with incompatible environment assumptions elsewhere, relocation coverage may be limited.

Study notes:
- This header is small but structurally important: most ns32k complexity in the `.c` file depends on these extra fix/frag fields existing.

## `sources/binutils-gdb/gas/config/tc-or1k.c`
Purpose: GAS backend for OpenRISC/OR1K built mostly on CGEN. It delegates instruction parsing/encoding to CGEN, provides pseudo-ops, relocation mapping, ELF flag finalization, and DWARF CFI defaults.

Important symbols/configuration:
- `or1k_insn`: wrapper for CGEN instruction state, fixups, and encoded buffer.
- `md_begin`: opens CGEN CPU descriptor with big-endian configuration and installs operand parser callback.
- `md_assemble`: calls `or1k_cgen_assemble_insn` and `gas_cgen_finish_insn`.
- `md_cgen_lookup_reloc`: currently only special-cases `OR1K_OPERAND_DISP26` to `BFD_RELOC_OR1K_REL_26`.
- `or1k_apply_fix`: delegates to `gas_cgen_md_apply_fix`, then marks TLS-related symbols thread-local.
- `.nodelay` pseudo-op sets `EF_OR1K_NODELAY` in `or1k_elf_final_processing`.

Dependencies:
- CGEN infrastructure: `cgen.h`, `opcodes/or1k-desc.h`, `opcodes/or1k-opc.h`, and `gas_cgen_*` helpers.
- ELF OR1K ABI definitions from `elf/or1k.h`.
- DWARF CFI support via `dw2gencfi.h`.

Integration role:
- This file is a thin architecture adapter between GAS generic logic and CGEN-generated assembler tables/encoders.
- It also provides target relocation serialization via `tc_gen_reloc` and section-relative pcrel origin calculation via `md_pcrel_from_section`.

Risks:
- `md_parse_option` is effectively stubbed; `-m` is declared but ignored, so machine selection/config growth is unfinished here.
- `md_convert_frag` is `/* FIXME */`; any future OR1K relaxable frags would need real implementation.
- `last_insn_had_delay_slot` is tracked but unused beyond assignment; delay-slot policy is not enforced in this file.
- Relocation lookup only handles an explicit operand case; additional operand types rely on CGEN-provided metadata/fixup state being correct.

Study notes:
- Compared with ns32k/pdp11, this backend is intentionally minimal because CGEN owns most syntax and encoding logic.
- The most target-specific code here is relocation post-processing and ELF/CFI metadata.

## `sources/binutils-gdb/gas/config/tc-or1k.h`
Purpose: target header configuring OR1K GAS behavior, target identity, fixup hooks, DWARF defaults, and ELF finalization.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_or1k`, `TARGET_FORMAT "elf32-or1k"`, `TARGET_BYTES_BIG_ENDIAN 1`.
- `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `MD_APPLY_SYM_VALUE(FIX) 0`.
- `md_apply_fix` is redirected to `or1k_apply_fix`; `tc_fix_adjustable` to `or1k_fix_adjustable`.
- `MD_PCREL_FROM_SECTION` uses `md_pcrel_from_section`.
- DWARF config: `TARGET_USE_CFIPOP`, `DWARF2_CIE_DATA_ALIGNMENT -4`, return column `9`, min instruction length `4`.
- `md_single_noop_insn "l.nop"`.

Dependencies:
- GAS expects these macros to shape generic fixup/CFI/relax behavior.
- Declared functions are implemented in `tc-or1k.c`.

Integration role:
- Bridges CGEN-driven instruction handling with ELF and DWARF conventions for OR1K.
- Makes the backend ELF-focused and big-endian by default.

Risks:
- Header promises generic relax support via `md_relax_table`, but the `.c` implementation for frag conversion is incomplete.
- Any mismatch between CGEN encoding assumptions and these fixed target macros would surface as linker/debug info issues rather than parse failures.

Study notes:
- Most interesting pieces are ABI-facing: pcrel origin, TLS-fix adjustability, ELF flags, and DWARF frame defaults.

## `sources/binutils-gdb/gas/config/tc-pdp11.c`
Purpose: GAS backend for PDP-11. It implements manual instruction parsing, CPU/extension option handling, PDP-11-specific byte ordering, relocation generation, and a few target pseudo-ops.

Important symbols/configuration:
- `struct pdp11_code`: compact parsed operand/instruction representation, including optional extra word and one relocation record.
- `pdp11_extension[]`, `asm_option[]`, `set_option`, `set_cpu_model`, `set_machine_model`: instruction-set and CPU-family feature gating.
- Parser helpers: `parse_reg`, `parse_ac5`, `parse_expression`, `parse_op_no_deferred`, `parse_op_noreg`, `parse_op`, `parse_fop`.
- `md_assemble`: looks up opcode metadata from `opcode/pdp11.h`, parses operands according to opcode form, emits base word and optional extension words/fixups.
- `md_number_to_chars` / `md_chars_to_number`: implement PDP-11 mixed-endian word ordering, especially for 32-bit values.
- Pseudo-ops: `.bss` switches subsection; `.even` aligns to 2-byte boundary.

Dependencies:
- `opcode/pdp11.h` supplies opcode tables, aliases, operand form enums, extension IDs, and instruction metadata.
- GAS expression/fixup APIs and BFD reloc enums, including PDP-11-specific `BFD_RELOC_PDP11_DISP_6_PCREL`.
- External `flonum_gen2vax` for immediate float literal conversion; `vax_md_atof` for floating constants.

Integration role:
- `md_begin` builds opcode/alias hash tables.
- `md_parse_option` exposes extension toggles and model presets through `-m`, `--cpu`, `--machine`, and `--pic`.
- `tc_gen_reloc` converts internal fixups to object relocations and adjusts addends for section VMA handling.
- `md_apply_fix` patches encoded instruction/data fields using PDP-11 layout rules and pcrel packing rules.

Risks:
- Parsing is heavily hand-written and syntax-sensitive; many failure paths depend on exact whitespace and punctuation handling.
- `md_apply_fix` manually inserts relocated bits into preexisting instruction words; wrong `fx_r_type` or field width would silently corrupt encoding.
- Several opcode forms only accept symbol operands for branches/displacements; unsupported expression forms fail late.
- PIC is tracked as an assembler option but not visibly consumed in this file beyond configuration state.

Study notes:
- The operand parser mirrors PDP-11 addressing modes directly, so reading `parse_op_no_deferred` is the fastest way to understand emitted mode bits.
- The backend distinguishes general registers and floating AC registers explicitly, with shared parsing but different legality checks.
- Endianness is unusual: 16-bit words are little-endian, but 32-bit values are stored as word-swapped pairs.

## `sources/binutils-gdb/gas/config/tc-pdp11.h`
Purpose: minimal PDP-11 target header defining target identity and one lexer tweak.

Important symbols/configuration:
- `TC_PDP11`, `TARGET_FORMAT "a.out-pdp11"`, `TARGET_ARCH bfd_arch_pdp11`, `TARGET_BYTES_BIG_ENDIAN 0`.
- `LEX_TILDE (LEX_BEGIN_NAME | LEX_NAME)`: allows `~` in names/tokens per GAS lexer flags.
- `md_operand(x)` is empty; operand preprocessing is done in the `.c` parser.
- Declares `md_chars_to_number`.

Dependencies:
- Relies on generic GAS target-header hooks; the implementation lives almost entirely in `tc-pdp11.c`.

Integration role:
- Selects a.out PDP-11 output and low-level lexer/endianness behavior used by generic GAS code.

Risks:
- Very little policy here; most risk is from the hardcoded output format if toolchain expectations differ.

Study notes:
- This header is intentionally thin; the interesting target behavior is almost all in the `.c` file.

## `sources/binutils-gdb/gas/config/tc-pj.c`
Purpose: GAS backend for PicoJava. It hashes opcode metadata, supports endian-selection pseudo-ops/options, parses relocation decorators like `%hi16/%lo16`, emits instructions/fake opcodes, and applies PJ-specific relocations.

Important symbols/configuration:
- `pending_reloc`: global state carrying a `%hi16`/`%lo16` relocation modifier from operand parse into fixup creation.
- `little` / `big` and pseudo-ops `.ml` / `.mb`: switch `target_big_endian`.
- `pj_cons_fix_new_pj`: custom `cons` fixup hook choosing code/data relocation kinds and honoring `pending_reloc`.
- `c_to_r`: maps operand descriptor codes from `opcode/pj.h` to BFD relocations.
- `ipush_code`: fake opcode expansion into two real instructions with `DIR16` and `HI16` relocations.
- `fake_opcode`, `alias`, `md_begin`: opcode-table initialization plus compatibility aliases.
- `md_assemble`: manual instruction parser/emitter using `pj_opc_info` metadata and per-operand fixups.
- `md_apply_fix`: writes final bytes for PJ-specific reloc types and respects code-vs-data endianness.

Dependencies:
- `opcode/pj.h` and external `pj_opc_info[512]` define the real instruction table and operand descriptors.
- GAS fixup/expression APIs and BFD PJ relocation enums such as `BFD_RELOC_PJ_CODE_HI16`, `..._DIR16`, `..._DIR32`.
- `dwarf2_emit_insn` for debug line integration.

Integration role:
- `md_begin` selects target arch/mach and builds the opcode namespace.
- `TC_CONS_FIX_NEW` is redirected in the header so data directives participate in PJ relocation conventions.
- `tc_gen_reloc` serializes fixups with `fx_addnumber` as addend.
- Endianness is target-global for data, but executable sections are always emitted big-endian in `md_number_to_chars`.

Risks:
- `pending_reloc` is implicit cross-function state; missed cleanup can leak relocation mode across operands. The file even checks this with `"Something forgot to clean up"`.
- `md_assemble` emits fixups for every operand based on table-driven sizes but does little operand-count/shape validation beyond expression parsing.
- Fake opcode `ipush` forbids relocation decorators and hardcodes a 6-byte expansion.
- Relaxation is intentionally unsupported; header macros fatal out if generic code tries to use it.

Study notes:
- The core design is “opcode table + reloc-decorator state machine,” much simpler than ns32k or PDP-11.
- Endianness behavior is nonuniform: code is always big-endian, data follows selected target endianness.

## `sources/binutils-gdb/gas/config/tc-pj.h`
Purpose: target header for PicoJava, defining target format selection, relocation/fixup hooks, pcrel origin, and explicitly disabling relax support.

Important symbols/configuration:
- `TARGET_ARCH bfd_arch_pj`, `TARGET_FORMAT (target_big_endian ? "elf32-pj" : "elf32-pjl")`.
- `LISTING_HEADER` also depends on `target_big_endian`.
- `TC_CONS_FIX_NEW` routes data-expression fixups to `pj_cons_fix_new_pj`.
- `md_pcrel_from(FIX)` computes pcrel relative to opcode start, one byte before operand field.
- `md_convert_frag` and `md_estimate_size_before_relax` are hard-fatal macros.
- `MD_APPLY_SYM_VALUE(FIX) 0`, `EXTERN_FORCE_RELOC 0`, and `tc_fix_adjustable` rejects vtable reloc adjustments.

Dependencies:
- Depends on global `target_big_endian` state managed in `tc-pj.c`.
- Declared hooks are implemented in `tc-pj.c`.

Integration role:
- Encodes the backend’s ABI-level decisions: ELF format split by endianness, no relaxation, operand-relative pcrel semantics, and custom data-fix creation.

Risks:
- Because relax hooks fatal, any accidental use of machine-dependent relaxation infrastructure would abort assembly.
- Target format and listing header vary dynamically with mutable endian mode; late switches could affect mixed-source expectations.

Study notes:
- This header is notable for enforcing “no relax” and for the unusual pcrel base of opcode start minus one-byte operand offset.
