## `sources/binutils-gdb/gas/config/tc-m32c.c`
- GAS backend for Renesas M16C/M32C. It selects CPU/ISA, initializes the CGEN assembler description, parses instructions, drives relaxation, and emits ELF/BFD relocations/fixups.
- Important configuration/state: `m32c_mach`, `cpu_mach`, `m32c_relax`, `m32c_flags`, and `m32c_isa`. `md_parse_option` supports `--m16c`, `--m32c`, `--relax`, and `--h-tick-hex`, updating ELF CPU flags and selected ISA.
- Instruction assembly is CGEN-based in `md_begin`/`md_assemble`, but there is target-local preprocessing for M32C-only indirect operand syntax via `m32c_indirect_operand`. That function rewrites `[[...]]` / `[abs]`, emits synthetic marker instructions like `src-indirect`, then re-enters `md_assemble`.
- Relaxation is table-driven but highly target-specific. `md_relax_table`, `subtype_mappings`, `insn_to_subtype`, `md_estimate_size_before_relax`, and `md_convert_frag` cooperatively widen branches/jumps/calls and patch opcode bytes manually. Linker-relax support uses custom relocs such as `BFD_RELOC_M32C_RL_JUMP`.
- Relocation integration is split across `md_cgen_lookup_reloc`, `m32c_cons_fix_new`, `m32c_apply_fix`, `tc_gen_reloc`, `m32c_force_relocation`, and `m32c_fix_adjustable`. The operand-to-reloc table is large and explicit, covering PC-relative and absolute 8/16/24/32-bit operand forms.
- Dependencies are the GAS core, BFD/ELF M32C definitions, and CGEN-generated opcode/operand metadata from `m32c-desc.h` and `m32c-opc.h`.
- Risks: many hard-coded opcode rewrites/addends in `md_convert_frag`; `abort()` on unmapped relax states; subtle recursion through `m32c_indirect_operand`; and mixed endian assumptions are easy to misread because CGEN is opened with `CGEN_ENDIAN_BIG` while data emission uses `number_to_chars_littleendian`.
- Study notes: trace `rl_for`/`relaxable` attributes from CGEN into `md_assemble`, then follow a relaxable branch through `frag` subtype selection into `md_convert_frag`.

## `sources/binutils-gdb/gas/config/tc-m32c.h`
- Macro glue layer that connects generic GAS hooks to the M32C backend implementation in `tc-m32c.c`.
- Sets target identity/configuration: `TC_M32C`, `TARGET_ARCH bfd_arch_m32c`, `TARGET_FORMAT "elf32-m32c"`, `TARGET_BYTES_BIG_ENDIAN 0`, `LISTING_HEADER`, and `H_TICK_HEX 1`.
- Wires custom hooks for start-of-line handling, fix application, fix adjustability, relocation forcing, constant fixups, relax scanning, and PC-relative base computation.
- `TC_START_LABEL` is customized to allow suffixes like `:Z`, `:S`, `:Q`, and `:G` to be parsed as instruction modifiers instead of labels, via `m32c_is_colon_insn`.
- `NOP_OPCODE` depends on the selected BFD machine, so the same backend header covers M16C and M32C opcode differences.
- Risks: behavior is macro-driven and tightly coupled to `.c` implementation details; label parsing semantics are nonstandard and easy to break if `m32c_is_colon_insn` changes.

## `sources/binutils-gdb/gas/config/tc-m32r.c`
- GAS backend for Renesas M32R/M32RX/M32R2. It handles option parsing, CGEN-based assembly, alignment, automatic and explicit parallel issue, PIC/GOT/PLT relocation handling, relaxation, and ELF flag emission.
- Core state includes `prev_insn`, `seen_relaxable_p`, `pic_code`, `m32r_relax`, `enable_m32rx`, `enable_special`, `enable_special_m32r`, `enable_special_float`, warning toggles, `use_parallel`, `optimize`, `m32r_flags`, and the unmatched HI-reloc list `m32r_hi_fixup_list`.
- `md_parse_option` supports architecture selection, endianness, parallel scheduling controls, hidden/bitinst/float instruction enables, unmatched-high warnings, `-KPIC`, and `-O` optimization. `allow_m32rx` updates both BFD architecture and the CGEN machine mask.
- `md_begin` initializes CGEN, operand-instance tables, a local `.sbss` section for `.scomm`, and a fake `.scommon` section/symbol. That makes this file responsible for both instruction encoding and some target-specific section model behavior.
- Assembly path is sophisticated. `assemble_two_insns` handles explicit `||` and `->`; `md_assemble` also tries to auto-pack adjacent 16-bit instructions into parallel pairs when hazards and relaxation rules permit. Hazard checks are implemented by `first_writes_to_seconds_operands`, `writes_to_pc`, and `can_make_parallel`.
- Alignment is semantic, not cosmetic: `fill_insn`, `m32r_handle_align`, and `m32r_fill_insn` enforce 32-bit boundaries for 32-bit instructions and resolve pending debug symbols without forcing premature NOPs.
- Relaxation supports short-to-long branch expansion with alignment-sensitive growth. `md_relax_table`, `m32r_relax_frag`, `md_estimate_size_before_relax`, and `md_convert_frag` emit either encoded displacements or linker-visible fixups for unresolved/external targets.
- PIC/reloc handling is extensive. `m32r_parse_name` parses `@GOT`, `@GOTOFF`, and `@PLT`; `m32r_check_fixup` and `m32r_cgen_record_fixup_exp` translate expression forms into reloc types; `m32r_frob_file` reorders unmatched HI16 relocs so they immediately precede matching LO16 relocs.
- Dependencies: GAS core, CGEN M32R descriptions, ELF M32R relocations, and BFD section/fixup machinery.
- Risks: multiple mutable global modes interact; explicit and implicit parallelization both mutate instruction order/fixup placement; PIC relocation correctness depends on fragile `opinfo` and fixup ordering; and several architecture/special-instruction checks are duplicated across code paths.
- Study notes: understand `prev_insn` and `seen_relaxable_p` first, then the HI16/LO16 matching pipeline, then the explicit/implicit parallel issue paths.

## `sources/binutils-gdb/gas/config/tc-m32r.h`
- Header bridge for the M32R backend, defining how GAS calls into `tc-m32r.c`.
- Target identity is dynamic: `TARGET_FORMAT` calls `m32r_target_format()`, and `LISTING_HEADER` depends on `target_big_endian`. Default object endianness is big-endian unless overridden.
- Enables M32R-specific syntax/semantics: `DOUBLEBAR_PARALLEL` for `||`, relax-table wiring, `TC_CGEN_MAX_RELAX 6`, custom alignment fill handling, and start-label logic that forces `m32r_fill_insn(0)` at labels.
- Hooks in backend-specific relocation/fixup behavior: custom adjustability, fixup recording (`md_cgen_record_fixup_exp`), file-finalization reorder pass (`tc_frob_file_before_fix`), force-relocation policy, section-change hook, pending-output flush, and ELF final processing.
- Defines `O_PIC_reloc` as `O_md1` and routes suffix parsing plus CGEN fixup-expression handling through M32R-specific code.
- Risks: many important behaviors are hidden behind macros; the label hook means parsing and alignment are coupled, not independent.

## `sources/binutils-gdb/gas/config/tc-m68851.h`
- Declarative PMMU opcode/register table fragment for Motorola 68851 support, intended to be included by a larger m68k assembler table when `m68851` is defined.
- Defines extra register identifiers (`TC`, `DRP`, `SRP`, `CRP`, `CAL`, `VAL`, `SCC`, `AC`, `BAD`, `BAC`, `PSR`, `PCSR`) layered on top of an existing register namespace beginning at `FPS+1`.
- The long body is pure instruction metadata: mnemonic, opcode/mask via `one(...)` or `two(...)`, and compact operand-pattern strings such as `"Bc"`, `"T3T9&s"`, `"*sP8"`, or `"Vs&s"`.
- Integration role is data-driven encoding/decoding, not logic. Another parser must understand the operand mini-language documented in the leading comments (`P`, `W`, `f`, `V`, `X`, `Y`, `Z`, `|`).
- Dependencies are implicit: this header assumes surrounding macros/types like `FPS`, `one`, and `two`, and inclusion in a context that consumes instruction table initializers.
- Risks: numeric register assignments can clash with surrounding m68k register enums; the file is not self-contained; operand grammar meaning lives elsewhere.
- Study notes: read it as ABI/encoding data, not control flow. The comments at the top are essential for decoding the operand strings.

## `sources/binutils-gdb/gas/config/tc-m68hc11.c`
- GAS backend for Motorola 68HC11, 68HC12, 68HCS12, and XGATE. It combines opcode-table construction, operand parsing, code emission, branch/indexed relaxation, fixup/reloc emission, and ELF flag control.
- Major configuration/state: `current_architecture`, `default_cpu`, `elf_flags`, branch/direct-mode policy flags, opcode statistics flags, and the opcode lookup structures `m68hc11_hash`, `m68hc11_sorted_opcodes`, and `m68hc11_opcode_defs`. `md_parse_option` selects CPU family and ABI/ELF feature bits.
- `md_begin` builds a writable filtered/sorted opcode set from `opcode/m68hc11.h`, duplicates certain branch forms and aliases (`cpd/cmpd`, etc.), then hashes each mnemonic to grouped mode metadata. This preprocessing is central to all later operand matching.
- Operand parsing is hand-written and architecture-aware. `get_operand` recognizes immediate modifiers `%hi/%lo/%page/%addr`, direct `*`, relative `.+/-`, register/indexed/address-indirect forms, 68HC12 pre/post inc-dec, PC-relative indexed addressing, and XGATE register/immediate forms. `find` and `find_opcode` progressively match parsed operands against the grouped opcode metadata.
- Emission is split between classic HC11/HC12 (`build_insn`, `build_jump_insn`, `build_dbranch_insn`, `build_indexed_byte`, `build_reg_mode`) and XGATE (`build_insn_xg`, plus many opcode-specific cases embedded directly in `md_assemble`). Fixup helpers `fixup8`, `fixup16`, `fixup24`, and `fixup8_xg` choose both encoding width and relocation kind.
- Relaxation is substantial. `md_relax_table`, `m68hc11_relax_frag`, `md_estimate_size_before_relax`, and `md_convert_frag` widen short branches into jumps/JSRs, invert conditional branches into skip+jump sequences, upgrade HC12 conditional branches to long forms, and choose 5/9/16-bit indexed displacement encodings.
- Relocation integration covers both ordinary ELF relocations and linker-relax markers: `tc_gen_reloc`, `tc_m68hc11_force_relocation`, `tc_m68hc11_fix_adjustable`, `md_apply_fix`, and `m68hc11_elf_final_processing`.
- Pseudo-ops are also target-meaningful: `.relax`, `.mode`, `.far`, `.interrupt`, `.nobankwarning`, plus MRI compatibility pseudos.
- Dependencies: GAS/BFD core, `opcode/m68hc11.h`, DWARF2 line tracking, and ELF M68HC11 relocation/flag definitions.
- Risks: parsing and matching are deeply stateful and architecture-branchy; many special cases are encoded with opcode bit tests and manual byte rewrites; XGATE support is partially inline rather than table-driven; and S12X `movb/movw` fallback handling is explicitly noted as a workaround for unsupported mode-table combinations.
- Study notes: start with `md_begin` table construction, then `get_operand` and `find_opcode`, then the relax/fixup pipeline. Those three regions explain most behavior.

## `sources/binutils-gdb/gas/config/tc-m68hc11.h`
- Header adapter for the 68HC11/68HC12 backend, exposing dynamic target selection to GAS.
- Uses backend functions for `TARGET_ARCH`, `TARGET_MACH`, `TARGET_FORMAT`, and `LISTING_HEADER`, because the target family is chosen at runtime from BFD defaults and `-m...` options.
- Declares big-endian output, MRI compatibility (`TC_M68K`, `NO_PSEUDO_DOT`), local numeric labels, DWARF line/address sizing overrides, and `.word` behavior.
- Wires relaxation and relocation policy through macros: custom relax table, custom `md_relax_frag` split for same-section vs cross-section handling, `TC_HANDLES_FX_DONE`, force-relocation hook, fix-adjustability hook, and ELF final processing/statistics hooks.
- `md_number_to_chars` is fixed to big-endian, while `md_operand(x)` is empty because this backend parses operands entirely inside `md_assemble`.
- Risks: significant backend behavior is hidden behind macro indirection, especially the custom relax dispatch and runtime-selected target identity.
