## `sources/binutils-gdb/opcodes/aclocal.m4`
- Purpose: generated Autoconf/Automake macro bundle for the `opcodes` subtree. It defines configure-time behavior for dependency tracking, maintainer mode, tarball creation, silent rules, install helpers, sanity checks, and Automake version gating.
- Important symbols/configuration: `AM_INIT_AUTOMAKE`, `_AM_DEPENDENCIES`, `AM_DEP_TRACK`, `AM_MAKE_INCLUDE`, `AM_SILENT_RULES`, `AM_PROG_INSTALL_STRIP`, `_AM_PROG_TAR`, `AM_SANITY_CHECK`. It hard-codes Automake `1.15.1` and warns if Autoconf is not `2.69`.
- Dependencies: standard Autoconf/Automake macro ecosystem plus included local macro files via `m4_include(...)`, notably `../bfd/*.m4`, `../config/*.m4`, and libtool macros. Those included files are part of the effective configure logic even though their contents are not shown here.
- Integration role: this is build-system source, not runtime code. It drives generation of `configure`, `Makefile.in`, dependency `.P*` stubs, install-strip behavior, ISA/tool probing, and packaging choices for the `opcodes` library build.
- Risks: generated file drift is explicit; regenerating with a different Autoconf/Automake can change semantics. Many macros assume traditional Unix tool behavior (`rm`, `make` include style, `tar`, `strip`, `ls -t`), so portability failures surface here first. Absolute expansion of `ac_aux_dir` hurts relocatability of configured trees.
- Study notes: start from `AM_INIT_AUTOMAKE` to understand top-level configure flow, then `_AM_DEPENDENCIES` for compiler dependency style probing. The trailing `m4_include` list is the bridge from generic Automake machinery to binutils-specific configure features.

## `sources/binutils-gdb/opcodes/alpha-dis.c`
- Purpose: Alpha AXP disassembler entry point for libopcodes via `print_insn_alpha`.
- Important symbols: `osf_regnames` and `vms_regnames` select ABI-specific register names; `print_insn_alpha` lazily builds `opcode_index[AXP_NOPS+1]` to bucket `alpha_opcodes` by major opcode, computes `isa_mask` from `info->mach`, reads a 32-bit little-endian instruction with `bfd_getl32`, validates operand extractors, then prints mnemonic and operands.
- Dependencies: `disassemble_info` callbacks (`read_memory_func`, `memory_error_func`, `fprintf_func`, `print_address_func`), and Alpha tables/types from `opcode/alpha.h` (`alpha_opcodes`, `alpha_num_opcodes`, `alpha_operands`, `AXP_*` flags/macros).
- Integration role: runtime consumer of the static opcode/operand metadata defined in `alpha-opc.c`. It is the formatting layer that turns table matches into textual disassembly.
- Risks: the static `opcode_index` lazy init is unsynchronized and assumes single-writer safety. Matching is “first valid opcode wins”, so table order in `alpha_opc.c` is semantically critical. Signed extraction uses `1 << operand->bits`; that assumes operand widths remain within safe `int` range. Unknown instructions degrade to `.long %#08x`.
- Study notes: the two-pass operand handling matters: first pass uses extractor validation for fake/constraint operands, second pass formats only real operands. ABI flavor selection is only register naming; ISA selection is driven by `info->mach`.

## `sources/binutils-gdb/opcodes/alpha-opc.c`
- Purpose: canonical Alpha opcode/operand database for assembler/disassembler use in libopcodes.
- Important symbols: helper insert/extract functions such as `insert_rba`/`extract_rba`, `insert_za`/`extract_za`, `insert_bdisp`/`extract_bdisp`, `insert_jhint`/`extract_jhint`, `insert_ev6hwjhint`/`extract_ev6hwjhint`; operand table `alpha_operands[]`; opcode table `alpha_opcodes[]`; exported counts `alpha_num_operands` and `alpha_num_opcodes`.
- Configuration/modeling: operand entries encode `bits`, `shift`, relocation id, operand flags, and optional insert/extract hooks. Macro families (`OPR`, `MEM`, `FP`, `BRA`, `SPCD`, `EV*HWMEM`, etc.) normalize Alpha encoding formats. ISA gating uses flags like `BASE`, `EV4`, `EV5`, `EV6`, `BWX`, `CIX`, `MAX`.
- Dependencies: `opcode/alpha.h` for structure layouts, flags, and relocation constants; `bfd.h` and `opintl.h` for reloc ids and translated diagnostics.
- Integration role: shared source of truth for Alpha instruction decoding/encoding. `alpha-dis.c` depends on its ordering and operand semantics; assemblers would use the same metadata for insertion and validation.
- Risks: table ordering is correctness-sensitive because the disassembler takes the first matching row; aliases/pseudos intentionally shadow more general instructions. The file is large and duplication-heavy, especially EV4/EV5/EV6 hardware load/store variants, making maintenance error-prone. There are visible uncertainty comments like `/* ??? 8 */` and `/* ??? 9 */` on some EV6 store encodings.
- Study notes: read the operand table before the opcode table; many “odd” mnemonics are explained by fake operands and pseudo entries. The comments explicitly distinguish aliases, pseudo-ops, and extra stylized forms, which matters when interpreting why multiple rows share the same encoding.

## `sources/binutils-gdb/opcodes/arc-dis.c`
- Purpose: full ARC disassembler implementation, including base ISA decoding, extension decoding, styled output, option parsing, and a higher-level instruction decode API.
- Important symbols:
  - State structs: `arc_operand_iterator` and private `arc_disassemble_info`.
  - Decode helpers: `find_format_from_table`, `find_format`, `operand_iterator_next`, `extract_operand_value`, `arc_insn_length`, `arc_opcode_to_insn_type`.
  - Extension/option plumbing: `add_to_decode`, `skip_this_opcode`, `parse_option`, `parse_cpu_option`, `parse_disassembler_options`, `arc_get_disassembler`, `disassembler_options_arc`, `print_arc_disassembler_options`, `arc_insn_decode`.
  - Data tables: `regnames`, `addrtypenames`, `cpu_types[]`.
- Dependencies: core disassembly API from `dis-asm.h`; ARC opcode model from `opcode/arc.h`; ELF machine data from `elf/arc.h` and `elf-bfd.h`; extension map services from `arc-ext.h`; public decode ABI from `arc-dis.h`; utility allocation/helpers from `libiberty.h`; translated messages from `opintl.h`.
- Integration role: central ARC runtime decoder for objdump/gdb/libopcodes. It not only prints instructions but also populates semantic metadata (`insn_type`, targets, delay slots, data size, writeback mode, explicit operands) consumed by `arc_insn_decode`.
- Behavior notes:
  - Supports 2/4/6/8-byte ARC instructions and optional LIMM fetch.
  - Distinguishes code vs non-code sections and falls back to `.byte/.short/.word` style data rendering.
  - Extension instructions are tried before the built-in opcode table.
  - `-M` options alter ISA mask, enabled extension classes, and immediate formatting.
- Risks: `info->private_data` is heap-allocated and never freed here, so lifetime is delegated outward. `MAX_DECODES` is fixed at 25 and only guarded by `assert`, which is not a production error path. Overlapping opcode spaces can trigger guessed-class warnings rather than deterministic decoding. Some correctness depends on ELF flags or explicit `-Mcpu=`/extension options.
- Study notes: this file is easiest to understand in layers: instruction length -> opcode lookup -> flag printing -> operand printing -> semantic metadata export. `arc_insn_decode` is effectively the structured API wrapper around textual disassembly.

## `sources/binutils-gdb/opcodes/arc-dis.h`
- Purpose: public ARC disassembler-side ABI for consumers that want structured decode results instead of just text output.
- Important symbols: enums `arc_ldst_writeback_mode`, `arc_ldst_data_size`, `arc_condition_code`, `arc_operand_kind`; structs `arc_insn_operand` and `arc_instruction`; function `arc_insn_decode`.
- Dependencies: relies on `bfd_vma`, `bool`, `insn_class_t`, `MAX_INSN_ARGS`, `disassemble_info`, and `disassembler_ftype`, which come from included transitive headers in implementation-side code.
- Integration role: bridges `arc-dis.c` internal decode state into a reusable, higher-level description of one instruction, including operands, control-flow classification, delay slot presence, writeback mode, and LIMM state.
- Risks: `struct arc_instruction.length` is documented as “without LIMM”, matching `arc-dis.c`; callers must not assume full byte span. Comments warn that displayed operand count may differ from the architecturally encoded count because fake operands and elided zero offsets are removed. ABI consumers depend on enum numeric stability.
- Study notes: this header documents the semantic contract more clearly than the implementation. The note about explicit vs encoded operands is important if building analysis tools on top of `arc_insn_decode`.

## `sources/binutils-gdb/opcodes/arc-ext-tbl.h`
- Purpose: macro-generated table fragment for ARC extension instruction definitions, especially QuarkSE/FP-related entries.
- Important symbols: common flag macros (`FLAGS_NONE`, `FLAGS_F`, `FLAGS_CC`, `FLAGS_CCF`), operand bundle macros (`ARG_32BIT_*`), generator macros `EXTINSN2OPF`, `EXTINSN2OP`, `EXTINSN3OP`, followed by concrete extension declarations such as `dsp_fp_flt2i`, `dsp_fp_i2flt`, `dsp_fp_sqrt`, `dsp_fp_div`, `dsp_fp_cmp`.
- Dependencies: expects opcode-encoding macros like `INSN2OP_*`, `MINSN2OP_*`, operand ids like `RA`, `RB`, `LIMM`, and CPU/class enums from ARC opcode headers.
- Integration role: compact source-generation layer for extension opcode table entries. It reduces boilerplate for families of related ARC extension encodings that share operand form permutations.
- Risks: macro expansion obscures the concrete rows produced, so debugging a bad decode requires mentally expanding many variants. A single macro mistake fans out across many synthetic opcode entries.
- Study notes: treat this as declarative table-generation, not procedural logic. The two/three-operand generator macros mirror the dynamic generation logic in `arc-ext.c` and show the expected operand-form explosion for ARC extension instructions.

## `sources/binutils-gdb/opcodes/arc-ext.c`
- Purpose: manages ARC extension metadata loaded from ELF sections and synthesizes extension opcode descriptors usable by the disassembler.
- Important symbols:
  - Internal map structures: `ExtAuxRegister`, `ExtCoreRegister`, `arcExtMap`.
  - Map lifecycle: `create_map`, `destroy_map`, `build_ARC_extmap`, `dump_ARC_extmap`.
  - Lookup APIs: `arcExtMap_insn`, `arcExtMap_coreRegName`, `arcExtMap_coreReadWrite`, `arcExtMap_condCodeName`, `arcExtMap_auxRegName`.
  - Opcode synthesis: `arcExtMap_genOpcode`.
- Dependencies: BFD section traversal and ELF contents loading; ARC extension declarations from `arc-ext.h`; `elf/arc.h`; libiberty allocation helpers.
- Integration role: runtime extension registry behind ARC disassembly. `arc_get_disassembler` loads `.arcextmap` / `.gnu.linkonce.arcextmap.*`, `arc-dis.c` consults this registry for extra core regs/aux regs/condition codes and for dynamically generated opcode patterns.
- Risks:
  - Global mutable singleton `arc_extension_map` is process-wide and not thread-safe.
  - `arcExtMap_genOpcode` heap-allocates synthetic opcode arrays but this file does not show any freeing after decode use.
  - `arcExtMap_insn` contains instruction “un-mangling” logic with architecture-sensitive bit interpretation; mistakes here misroute extension decoding globally.
  - The record parser trusts serialized section layout and does limited validation beyond record length terminators.
- Study notes: the key split is static metadata vs generated opcode rows. `create_map` imports extension names and identifiers; `arcExtMap_genOpcode` converts one extension description into many ARC opcode-table-shaped variants so the normal decoder can reuse its table machinery.

## `sources/binutils-gdb/opcodes/arc-ext.h`
- Purpose: public declaration layer for ARC extension-map support and extension opcode generation.
- Important symbols: enums `ExtOperType` and `ExtReadWrite`; macro `INSERT_XOP`; struct `ExtInstruction` (`extInstruction_t`); API declarations for `build_ARC_extmap`, the lookup helpers, `arcExtMap_insn`, `arcExtMap_genOpcode`, and `dump_ARC_extmap`.
- Configuration: defines `UNMANGLED`, which affects instruction minor-opcode interpretation in `arc-ext.c`; also defines `IGNORE_FIRST_OPD`.
- Dependencies: `opcode/arc.h` for ARC opcode structs, operand/flag array sizes, and ISA constants.
- Integration role: shared contract between ARC extension loader/generator code and ARC disassembler consumers. `INSERT_XOP` is the template used by `arcExtMap_genOpcode` to populate synthetic `struct arc_opcode` rows.
- Risks: compile-time flags like `UNMANGLED` materially change decode behavior. `INSERT_XOP` hard-codes `insn_class = ARITH` and `subclass = NONE` for generated ops, which may be intentionally coarse and could limit richer classification for extension instructions.
- Study notes: this header explains the serialized extension-map concept more directly than the implementation. The distinction between extension records and generated opcode-table entries is the core mental model.

## `sources/binutils-gdb/opcodes/arc-fxi.h`
- Purpose: large generated-style collection of ARC operand insert/extract helpers for immediate fields, aligned branch offsets, short-form operands, and LIMM placeholders.
- Important symbols: paired `insert_*` / `extract_*` functions such as `insert_uimm6_20`, `extract_simm12_20`, `insert_simm21_a32_5`, `extract_uimm7_13_s`, plus placeholder no-op handlers like `insert_limm` / `extract_limm` and `insert_limm_s` / `extract_limm_s`.
- Dependencies: uses `_()` for translated diagnostics and `bool`/`ATTRIBUTE_UNUSED`; intended to be included where ARC operand descriptors reference these helpers.
- Integration role: low-level bitfield codec library for ARC assembler/disassembler tables. Operand descriptors in ARC opcode metadata can point to these helpers instead of relying on generic shift/mask extraction.
- Risks: many helpers assume aligned targets and report errors only through `errmsg`; callers must check that channel. Since this is repetitive bit-manipulation code, copy/paste or generator bugs can be systematic. Placeholder LIMM helpers returning zero/no-op are only safe if higher-level logic handles LIMM specially, which `arc-dis.c` does.
- Study notes: comments encode the exact mask and instruction bit layout for each helper, making this file useful as the concrete bitfield reference. For disassembly study, focus on extractors used by PC-relative and aligned operands first.
