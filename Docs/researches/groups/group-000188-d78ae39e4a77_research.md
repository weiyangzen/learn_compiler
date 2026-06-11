## `sources/binutils-gdb/gas/config/tc-mep.c`

- Purpose: GAS backend for Toshiba MeP. It owns option parsing, instruction assembly, VLIW/core mode handling, relaxation, relocation selection/application, ELF section flag handling, and final fixup ordering.
- Important state and symbols:
  - `mep_insn` captures a parsed instruction plus CGEN fields, emitted bytes, saved fixups, and operand indices for deferred VLIW handling.
  - Global mode/config state: `mode` (`CORE`/`VLIW`), `pluspresent`, `allow_disabled_registers`, `library_flag`, `mep_cop`, `optbits`, `optbitset`.
  - Pseudo-ops: `.vliw`, `.core`, `.vtext`, `.noregerr`, plus `.word`.
  - Command-line switches map to per-feature opcode enable bits and endian/config selection via `md_parse_option`.
- Dependencies:
  - Heavy integration with GAS CGEN helpers (`gas_cgen_*`, `cgen_*`) for parse/encode/fixup pipelines.
  - ELF/BFD hooks drive arch/mach selection, private flags, section flags, reloc emission, and relaxation (`bfd_set_private_flags`, `bfd_default_set_arch_mach`, `gas_cgen_record_fixup`, `fixS`, `fragS`).
  - MeP ISA/config metadata comes from `opcodes/mep-desc.h`, `opcodes/mep-opc.h`, and `elf/mep.h`.
- Integration role:
  - `md_begin` initializes CPU description, parse callback, machine/endian choice, and output ELF flags.
  - `md_assemble` is the main dispatcher: core mode emits one instruction immediately; VLIW mode queues instructions, validates bundle legality, inserts matching NOPs when required, then flushes via `mep_process_saved_insns`.
  - Relaxation support is target-specific: `md_relax_table`, `subtype_mappings`, `md_estimate_size_before_relax`, `mep_relax_frag`, and `md_convert_frag` rewrite short branches into longer forms or synthetic multi-insn forms.
  - Relocation hooks (`md_cgen_lookup_reloc`, `mep_apply_fix`, `md_pcrel_from_section`, `mep_frob_file`, `mep_force_relocation`) adapt CGEN/GAS generic behavior to MeP ABI requirements.
- Notable behavior:
  - `mep_parse_operand` intentionally rejects `$foo`-style literals so misspelled registers do not silently become symbols.
  - `mep_check_for_disabled_registers` decodes emitted instruction bits to reject use of special registers gated by optional MUL/DIV, COP, or DEBUG features.
  - `mep_frob_file` reorders unmatched HI16 fixups to immediately precede the matching LO16 fixup, which is required for MeP linker carry handling.
  - IVC2 coprocessor bundling has its own packing path (`mep_check_ivc2_scheduling`) and writes packed slot bits manually into the frag buffer.
- Risks:
  - A large amount of scheduling/packing logic depends on raw bit patterns, instruction lengths, and hard-coded opcode names (`nop`, `cpnop16`, `cpnop32`, `cpnop48`); changes in opcode tables can break bundling subtly.
  - Several fatal paths indicate assumptions rather than recovery, especially around unsupported internally parallel bundles and nonexistent NOP combinations.
  - Relaxation rewrites mutate opcode bytes directly and switch operand reloc types conditionally; this is fragile around endianness and pseudo-64-bit branch forms.
- Study notes:
  - Read in order: `md_begin` -> `md_assemble` -> `mep_process_saved_insns` -> scheduling helpers -> relaxation functions -> relocation hooks.
  - The main conceptual split is “CGEN handles individual insns” while this file handles MeP-specific bundle legality, relaxation policy, and ELF relocation semantics.

## `sources/binutils-gdb/gas/config/tc-mep.h`

- Purpose: target configuration header wiring GAS generic machinery to the MeP backend in `tc-mep.c`.
- Important configuration:
  - Declares the target as `TC_MEP`, sets `TARGET_ARCH` to `bfd_arch_mep`, and chooses output format dynamically with `TARGET_FORMAT` based on `target_big_endian`.
  - Enables complex reloc expressions with `OBJ_COMPLEX_RELC` and raises CGEN fixup capacity with `GAS_CGEN_MAX_FIXUPS 10`.
  - Defines VLIW-related constants: `CORE`, `VLIW`, `MAX_PARALLEL_INSNS`, `VTEXT_SECTION_NAME`.
- Integration hooks:
  - Redirects generic GAS callbacks/macros to MeP implementations: `md_apply_fix`, `MD_PCREL_FROM_SECTION`, `tc_frob_file`, `tc_fix_adjustable`, `TC_FORCE_RELOCATION`, `md_relax_frag`, `md_prepare_relax_scan`, `md_flush_pending_output`, `tc_unrecognized_line`, `md_cleanup`.
  - `TC_START_LABEL` forces pending VLIW output to flush before label definition, preventing bundles from leaking across labels.
  - ELF special section support is declared through `md_elf_section_letter`, `md_elf_section_flags`, and `ELF_TC_SPECIAL_SECTIONS` for `.vtext`.
- Risks:
  - Macro wiring is dense; small changes in callback names or required semantics can desynchronize generic GAS expectations from MeP-specific behavior.
  - `TARGET_FORMAT` depends on a mutable global endian flag, so option-order or initialization mistakes would affect object format selection.
- Study notes:
  - Treat this file as the ABI between generic GAS and the MeP backend.
  - The obsolete-looking `EXP_PAR_INSN` enum appears unused in the visible implementation, so it may be historical scaffolding.

## `sources/binutils-gdb/gas/config/tc-metag.c`

- Purpose: GAS backend for Imagination Meta. It implements a mostly hand-written parser/encoder for GP, FPU, DSP, and DSP+FPU instructions, plus relocation parsing/application, alignment padding, and command-line CPU/FPU/DSP selection.
- Important symbols and parser structure:
  - `metag_insn` is the central parsed-insn record: instruction class, split condition, final bits/length, FPU/DSP modifiers, and at most one relocation.
  - `metag_addr` models address operands, including base/offset regs, increment modes, immediate expressions, and per-address reloc types.
  - Parser dispatch is table-driven: mnemonic lookup (`mnemonic_htab`) returns one or more `insn_template` entries, then `insn_parsers[encoding]` selects a specialized encoder routine.
  - Prefix decoding in `parse_prefix` is substantial: `F...` adds width/action flags and split conditions for FPU; `D...` adds DSP width/action/modifier flags and optional DSP-FPU mixed mode.
- Dependencies:
  - Uses GAS core expression/fixup APIs (`expression`, `fix_new_exp`, `frag_more`, `dwarf2_emit_insn`).
  - Uses Meta opcode/register/template tables from `opcode/metag.h`.
  - Uses `hashtab.h` for mnemonic/register/condition lookup tables built lazily on first assembly.
- Integration role:
  - `md_parse_option` interprets `-mcpu=`, `-mfpu=`, and `-mdsp=` by prefix-matching against option tables; `md_show_usage` exposes these.
  - `md_begin` initializes character classification tables; actual opcode/register hash tables are built lazily in `md_assemble`.
  - `md_assemble` parses prefixes, validates requested optional units (`mfpu_opt`, `mdsp_opt`), parses one instruction, and emits bytes plus reloc if needed.
  - `metag_parse_name` teaches GAS symbol parsing about `@GOTOFF`, `@GOT`, `@PLT`, and TLS suffixes by encoding them as `O_PIC_reloc`/`X_md`.
  - Relocation flow is split across parse-time tagging (`parse_imm*`, `parse_imm_addr`), `tc_gen_reloc`, `metag_force_relocation`, `metag_fix_adjustable`, and `md_apply_fix`.
- Notable behavior:
  - Parsing is very syntax-driven and largely validates encoding legality inline: unit pairing, short-unit requirements, immediate ranges, accumulator legality, quickrot constraints, DSP template forms, and memory-update restrictions.
  - Many helpers support multiple operand grammars for the same mnemonic, especially in DSP and FPU/DSP space (`parse_dalu` is the most complex).
  - Alignment handling is custom: `metag_handle_align` fills odd bytes with zero then emits repeated 4-byte noops for code alignment.
  - No assembler relaxation is implemented; `md_estimate_size_before_relax` and `md_convert_frag` abort if called.
- Risks:
  - The backend is large and mostly manual bitfield packing. Bugs are likely to be encoding-specific and hard to isolate, especially in DSP/FPU mixed instructions and template definitions.
  - Many parse helpers mutate `input_line_pointer` or temporarily edit strings around GAS expression parsing (`parse_addr_offset` around `"++"`), which is fragile.
  - Hash tables assume collision-free insertion in some tables via `gas_assert`; this relies on the static opcode/register tables being internally consistent.
  - Some command-line option matching is prefix-based (`strncmp` with provided length), so abbreviated CPU/FPU/DSP names are accepted; that can be convenient but ambiguous if tables grow.
- Study notes:
  - Best reading path: `md_assemble` -> `parse_prefix` -> `parse_insn` -> the relevant `parse_*` encoder for a family.
  - For ABI/reloc work, focus on `parse_imm8/16/19`, `parse_imm_addr`, `metag_parse_name`, `output_insn`, `tc_gen_reloc`, and `md_apply_fix`.
  - For DSP work, `parse_dalu` and template helpers are the center of gravity.

## `sources/binutils-gdb/gas/config/tc-metag.h`

- Purpose: target configuration header connecting generic GAS hooks to the Meta backend.
- Important configuration:
  - Declares `TC_METAG`, `TARGET_ARCH bfd_arch_metag`, fixed `TARGET_FORMAT "elf32-metag"`, little-endian output, local numeric labels, and `DIFF_EXPR_OK`.
  - Declares `O_PIC_reloc` as `O_md1`, which is the key expression opcode used by `metag_parse_name` and the immediate parsers for GOT/PLT/TLS handling.
- Integration hooks:
  - Redirects fixup/reloc policy through `metag_fix_adjustable`, `metag_force_relocation`, and `MD_PCREL_FROM_SECTION`.
  - Enables `TC_HANDLES_FX_DONE`, meaning the backend explicitly controls `fx_done` in `md_apply_fix`.
  - Custom code alignment is wired with `HANDLE_ALIGN` and `MAX_MEM_FOR_RS_ALIGN_CODE`.
  - Installs custom symbol-suffix parsing through `md_parse_name` and marks the assembler as case-sensitive while extending legal symbol chars with `metag_symbol_chars`.
- Risks:
  - `TC_CASE_SENSITIVE` plus custom symbol-character support means parser behavior is intentionally stricter/different from many GAS targets; name handling bugs would surface in the frontend, not linker stages.
  - The custom `O_PIC_reloc` contract is shared implicitly with `tc-metag.c`; mismatches here would break reloc parsing in subtle ways.
- Study notes:
  - This file is compact but important: it explains which parts of GAS are delegated to target-specific Meta logic and highlights that Meta’s reloc/symbol parsing is more customized than its fixed-endian object format suggests.
