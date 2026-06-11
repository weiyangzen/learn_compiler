## `sources/binutils-gdb/gas/config/tc-ia64.h`
- Purpose: target hook header wiring GAS core to the IA-64 backend implementation in `tc-ia64.c`, plus IA-64-specific unwind-record type definitions used by assembler/runtime object generation.
- Important configuration: endianness defaults depend on `TE_HPUX` (`TARGET_BYTES_BIG_ENDIAN`, `MD_FLAGS_DEFAULT`); target format comes from `ia64_target_format()`, arch is `bfd_arch_ia64`, `HOST_SPECIAL_INIT` is `ia64_init`, and many GAS hooks are redirected via macros (`md_finish`, `md_parse_name`, `TC_VALIDATE_FIX`, `MD_PCREL_FROM_SECTION`, `HANDLE_ALIGN`, etc.).
- Important symbols/types: `ia64_segment_info_type` stores per-section endian override; `ia64_fix` carries operand and byte-order metadata for a fixup; unwind constants `UNW_R*`, `UNW_P*`, `UNW_B*`, `UNW_X*`; enums/structs `unw_record_type`, `unw_r_record`, `unw_p_record`, `unw_b_record`, `unw_x_record`, `unwind_record`.
- Dependencies: pulls ISA/ELF definitions from `opcode/ia64.h` and `elf/ia64.h`; assumes many backend functions exist in `tc-ia64.c`; relies heavily on GAS frag/fix/symbol abstractions and BFD reloc codes.
- Integration role: declares all target-specific parsing, relocation, section, alignment, DWARF, relax, and symbol canonicalization hooks that GAS uses while assembling IA-64 objects.
- Risks: behavior is macro-dense and configuration-sensitive (`TE_HPUX`, `TE_VMS`); many invariants are enforced indirectly, e.g. `md_frag_check` requires code frags to land on 16-byte boundaries, and unimplemented long/short jump hooks hard-fail with `as_fatal`.
- Study notes: this file is the map of backend responsibilities. To understand IA-64 GAS behavior, follow the hook macros first, then the unwind record layouts and `TC_FORCE_RELOCATION_LOCAL` policy.

## `sources/binutils-gdb/gas/config/tc-ip2k.c`
- Purpose: CGEN-based GAS backend for Scenix IP2K/IP2xxx, handling instruction assembly, target options, section alignment behavior, and relocation policy.
- Important symbols/configuration: `ip2k_insn` is the per-instruction CGEN work buffer; `force_code_align` tracks whether an executable section switch should force word alignment; `ip2k_mach`/`ip2k_mach_bitmask` are selected by `--mip2022` or `--mip2022ext`.
- Key functions: `md_begin` opens the CGEN CPU descriptor and sets big-endian mode; `md_assemble` assembles one instruction and adds special `BFD_RELOC_IP2K_PC_SKIP` parsing for unconditional skip instructions; `md_cgen_lookup_reloc` maps operands to IP2K relocations; `ip2k_force_relocation` keeps many relocs for the linker; `ip2k_apply_fix` has special FR-field preservation logic; `ip2k_elf_section_flags` marks code sections so later section changes trigger alignment.
- Dependencies: GAS core (`as.h`, `subsegs.h`), CGEN (`cgen.h`, `ip2k-desc.h`, `ip2k-opc.h`), ELF definitions (`elf/common.h`, `elf/ip2k.h`), and standard ELF section helpers like `obj_elf_section`.
- Integration role: binds CGEN instruction descriptions into GAS, customizes text/section pseudo-ops, and ensures section changes into code keep required alignment semantics.
- Risks: relaxation is explicitly unsupported (`md_estimate_size_before_relax` fatals); `md_pcrel_from` aborts if reached; skip relocation setup is special-case logic that depends on parse-time address expression handling; `ip2k_apply_fix` mutates raw encoded operands and is sensitive to operand layout.
- Study notes: the backend is relatively thin because CGEN handles most encode/decode work. The non-CGEN-heavy areas worth studying are section alignment and the forced-relocation/fixup exceptions.

## `sources/binutils-gdb/gas/config/tc-ip2k.h`
- Purpose: target hook header for the IP2K assembler backend.
- Important configuration: fixed target format `elf32-ip2k`, arch `bfd_arch_ip2k`, big-endian output, numeric local labels enabled, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`, `%` binary literal prefix, and `//` comments enabled.
- Important hooks: `md_apply_fix` is redirected to `ip2k_apply_fix`; `TC_FORCE_RELOCATION` to `ip2k_force_relocation`; `tc_gen_reloc` to `gas_cgen_tc_gen_reloc`; `md_elf_section_flags` to `ip2k_elf_section_flags`; `md_operand` to `gas_cgen_md_operand`.
- Dependencies: assumes CGEN relocation generation and operand handling; imports `flagword`/`bfd_vma` usage through GAS/BFD headers included elsewhere.
- Integration role: exposes the minimal policy choices that make the C file participate in GAS: relocation forcing, section-flag hook, and apply-fix behavior.
- Risks: `EXTERN_FORCE_RELOC` is hard-disabled, so symbol override semantics are intentionally minimal; correctness relies on the C file’s custom relocation policy for code/text references.
- Study notes: most backend behavior is policy expressed as macros here; read this alongside `tc-ip2k.c` to see which GAS extension points are actually exercised.

## `sources/binutils-gdb/gas/config/tc-iq2000.c`
- Purpose: CGEN-based assembler backend for IQ2000, extended with macro support, delay-slot/load-delay diagnostics, HI16/LO16 relocation ordering, and target pseudo-ops.
- Important symbols/configuration: `iq2000_insn` is the per-instruction CGEN buffer; default machine/flags are `bfd_mach_iq2000`/`EF_IQ2000_CPU_IQ2000`; `procS` tracks `.ent`/`.end` procedure metadata; `iq2000_hi_fixup_list` records unmatched HI16-style fixups.
- Key functions:
  - `iq2000_load_macros`/`iq2000_add_macro` install assembler macros like `abs`, `la`, branch pseudos, `li`, `ori32`, `andi32`.
  - `md_assemble` emits instructions then performs hazard checks: yield in delay slot, even-register requirement for paired loads, and warnings for load-delay register use.
  - `md_cgen_lookup_reloc` maps operand classes to reloc codes.
  - `iq2000_cgen_record_fixup_exp` and `iq2000_frob_file` preserve HI16/LO16 ordering so linker carry handling works.
  - Directive handlers `s_iq2000_set`, `s_iq2000_ent`, `s_iq2000_end`, plus ignored `frame/mask` handlers.
- Dependencies: GAS core/macro infrastructure (`macro.h`, `sb.h`, hash tables), CGEN opcode tables, ELF definitions, section helpers, symbol/fixup APIs.
- Integration role: combines generic CGEN assembly with IQ2000-specific assembler UX: target macros, procedure directives, hazard diagnostics, and relocation-table ordering guarantees.
- Risks: no real relaxation support; many behavior checks are mnemonic/attribute-string based (`strcmp` on `"j"`, `"jal"`, `"ldw"`); HI16/LO16 repair mutates section fixup linked lists late, so correctness depends on fixup sequencing invariants.
- Study notes: the most nontrivial logic is not instruction encoding but postprocessing: hazard warnings and HI/LO relocation pairing. The macro table also documents intended pseudo-instruction surface area.

## `sources/binutils-gdb/gas/config/tc-iq2000.h`
- Purpose: target hook header for the IQ2000 backend.
- Important configuration: target format `elf32-iq2000`, arch `bfd_arch_iq2000`, big-endian, numeric local labels, `DIFF_EXPR_OK`, `WORKING_DOT_WORD`.
- Important hooks: `md_apply_fix` uses generic CGEN fix application; `MD_PCREL_FROM_SECTION` uses `md_pcrel_from_section`; `tc_frob_file()` runs `iq2000_frob_file`; `md_cgen_record_fixup_exp` is overridden to trap HI16/LO16; `TC_FORCE_RELOCATION` maps to `iq2000_force_relocation`; `tc_gen_reloc` uses CGEN’s reloc generation.
- Dependencies: depends directly on the relocation-ordering logic and fix-adjustability policy defined in `tc-iq2000.c`.
- Integration role: this header is the contract that tells GAS which IQ2000 behaviors must happen during fixup creation, section-relative PC calculation, and final relocation emission.
- Risks: the backend relies on late `tc_frob_file()` surgery for correctness, so skipping or altering that hook would break HI/LO relocation pairing.
- Study notes: the header highlights the backend’s two unusual extension points: custom fixup recording and final-file fixup reordering.

## `sources/binutils-gdb/gas/config/tc-kvx.c`
- Purpose: full custom GAS backend for KVX, covering parsing/tokenization integration, bundling, execution-unit/resource checks, multi-word immediate extension handling, pseudo-relocations, ELF/CFI support, function metadata directives, and custom relocation/fixup emission.
- Important symbols/configuration:
  - Global `env` holds target params/options (`abi`, `osabi`, `core`, PIC flags, `arch_size`, diagnostics/resource-check switches, etc.).
  - `kvxinsn` represents one assembled instruction plus extra IMMX words and up to two fixups.
  - Global bundle state: `insbuf`, `immxbuf`, `insncnt`, `immxcnt`, `inside_bundle`, `label_fixes`.
  - `PARALLEL_BIT` marks non-final syllables in a bundle.
- Key subsystems:
  - Option handling: `--march`, PIC/no-PIC, `--check-resources`, `--generate-illegal-code`, `--dump-table`, `--dump-insn`, `--m32`, diagnostics switches, all update `env`.
  - Assembly pipeline: `assemble_tokens` selects opcode formats from `env.opcode_hash`; `insert_operand` resolves registers/modifiers/immediates and builds reloc/IMMX records; `assemble_insn` populates words and IMMX separation; `emit_insn` writes binary words and creates fixups.
  - Bundling: `kvxinsn_compare`, `kvx_reorder_bundle`, `kvx_check_resource_usage`, and `md_assemble` cooperate to validate bundle composition, assign execution units, sort syllables, and emit IMMX in tag order.
  - Parsing hooks: `md_operand` parses `@pseudo(...)` relocation functions into `O_pseudo_fixup`; `kvx_md_start_line_hook` rewrites `;;` bundle terminators into a synthetic `BE` opcode and rejects malformed bundle-stop syntax.
  - Relocations/fixups: `md_apply_fix`, `kvx_cons_fix_new`, `tc_gen_reloc`, `kvx_force_reloc`, `kvx_force_reloc_sub_same`, `kvx_validate_sub_fix`, `kvx_handle_align`.
  - ELF/debug support: `.proc`/`.endp`/`.type`, automatic function size/type marking, DWARF CFA defaults, register-to-DWARF mapping.
- Dependencies: heavy dependence on KVX opcode/core tables from `opcode/kvx.h`, BFD relocation/howto APIs, ELF KVX definitions, GAS frag/fix/symbol infrastructure, custom parser helpers declared in `tc-kvx.h`.
- Integration role: this is a largely standalone assembler frontend/backend inside GAS, with far more target-owned logic than CGEN-based ports. It owns syntax normalization, instruction scheduling constraints, relocation formation, and bundle semantics.
- Risks:
  - Many hard failures (`as_fatal`) on malformed bundles, unsupported relocations, resource overuse, or internal assumptions.
  - Global mutable state (`inside_bundle`, `last_proc_sym`, `immxcnt`, label postponement) makes control flow sensitive to parse order.
  - Bundling/resource logic is partly described as “hack” and assumes bundling classes are currently identical across cores.
  - `md_apply_fix` only handles a subset of relocation types directly and fatals on unsupported ones.
- Study notes: start with `md_begin`, then `md_assemble`, then the bundling helpers. `insert_operand` and `md_apply_fix` are the highest-value places for understanding relocation encoding and IMMX splitting.

## `sources/binutils-gdb/gas/config/tc-kvx.h`
- Purpose: KVX target header defining assembler environment structures, token model, and GAS hook macros.
- Important symbols/types:
  - Token structures: `token_s`, `token_list`, `token_class`, `token_classes`.
  - Assembler state: `kvx_as_options`, `kvx_as_params`, `kvx_as_env`.
  - `O_pseudo_fixup` aliases `O_md1` for custom relocation pseudo-functions.
- Important configuration: dynamic target format via `kvx_target_format()`, little-endian output, `WORKING_DOT_WORD`, `REPEAT_CONS_EXPRESSIONS`, custom fix/symbol extra fields, listing configuration, `DIFF_EXPR_OK`, CFI support, no subsection post-alignment.
- Important hooks: label hooks (`tc_frob_label`, `tc_check_label`), line hook, emitted noop hook, relocation forcing policies, subtraction-validation hooks, custom `TC_CONS_FIX_NEW`, alignment handler, DWARF/CFI callbacks.
- Dependencies: includes `opcode/kvx.h`, ELF KVX definitions, hash table support, and assumes external parser/setup functions such as `parse`, `setup`, `cleanup`.
- Integration role: formalizes the large amount of KVX-specific state and redirects GAS core behavior into KVX-owned implementations.
- Risks: several macros aggressively override default GAS behavior (`tc_fix_adjustable`-style logic via relocation hooks, always custom align handling, local subtraction validation); correctness depends on consistent use of custom pseudo-fixup and parser APIs.
- Study notes: this header is essential for understanding what parts of KVX are conventional GAS and what parts are effectively a target-specific assembler framework embedded in GAS.

## `sources/binutils-gdb/gas/config/tc-lm32.c`
- Purpose: CGEN-based assembler backend for Lattice Mico32, with lightweight option parsing for optional ISA features and standard relocation/fixup hooks.
- Important symbols/configuration: `lm32_insn` is the per-instruction CGEN buffer; `config` bitmask tracks optional features such as multiply/divide/barrel-shift/sign-extend/user/icache/dcache/break, toggled by `-m...-enabled` options.
- Key functions:
  - `md_begin` initializes CGEN and sets arch/mach to LM32.
  - `md_number_to_chars` and `md_atof` honor runtime `target_big_endian`.
  - `md_assemble` delegates encoding to CGEN.
  - `md_cgen_lookup_reloc` maps LM32 operands to GOT/GOTOFF/GPREL/HI16/LO16/branch/call reloc types.
  - `md_pcrel_from_section` avoids resolving undefined/out-of-section/external symbols.
  - `lm32_fix_adjustable` blocks adjustment of VTABLE relocs.
  - `md_apply_fix` zeroes weak-symbol values before deferring to CGEN generic fix logic.
- Dependencies: GAS core, CGEN-generated LM32 desc/opc headers, ELF LM32 reloc definitions, BFD APIs.
- Integration role: mostly a thin CGEN shell with explicit relocation mapping and a few symbol-resolution policies.
- Risks: several unsupported paths abort (`md_pcrel_from`, relaxation hooks); the `config` feature bitmask is parsed here but no visible code in this file enforces instruction availability, so gating likely occurs elsewhere or not at all in this subset.
- Study notes: the backend’s interesting parts are relocation mapping and weak-symbol fixup behavior; most instruction semantics are outsourced to CGEN.

## `sources/binutils-gdb/gas/config/tc-lm32.h`
- Purpose: target hook header for LM32.
- Important configuration: target format `elf32-lm32`, arch/mach constants, big-endian default, numeric local labels, `WORKING_DOT_WORD`, no custom `md_operand`, `tc_gen_reloc` delegated to CGEN.
- Important hooks: `MD_PCREL_FROM_SECTION` uses section-aware PC-relative calculation; `tc_fix_adjustable` is redirected to `lm32_fix_adjustable`.
- Dependencies: assumes CGEN generic relocation generation and the `lm32_fix_adjustable` policy in the C file.
- Integration role: minimal glue layer exposing LM32’s few policy decisions to GAS.
- Risks: correctness of PC-relative handling depends on GAS using `md_pcrel_from_section` rather than the aborting `md_pcrel_from`.
- Study notes: this header reflects how small the target-specific surface is for LM32 compared with KVX/LoongArch.

## `sources/binutils-gdb/gas/config/tc-loongarch.c`
- Purpose: full-featured LoongArch GAS backend handling opcode matching, macro expansion, register/ABI option setup, relaxation-aware branch/alignment generation, extensive relocation synthesis, TLS handling, and DWARF/CFA integration.
- Important symbols/configuration:
  - `loongarch_cl_insn` is the core per-instruction object: parsed args, matched opcode, reloc list, relax metadata, binary encoding, emitted fixups, and macro-expansion flags.
  - Global option state is driven through `LARCH_opts`; `loongarch_after_parse_args` initializes ABI defaults, enabled ISA subsets, and register alias hash tables.
  - Relax constants `RELAX_BRANCH_16/21/26` encode branch-frag subtypes; alignment handling uses `align_hash` and per-section `.Lla-relax-align` symbols.
- Key subsystems:
  - Option parsing: ABI/float ABI, addressing model toggles, relax/norelax, thin add/sub, ignore-start-align.
  - Opcode matching: `get_loongarch_opcode` walks enabled ASE tables and uses `loongarch_foreach_args` with `loongarch_args_parser_can_match_arg_helper` to parse operands, immediates, labels, reloc pseudo-syntax, and register aliases.
  - Macro expansion: `loongarch_assemble_INSNs` supports semicolon-separated expansions, internal labels, `pcadd_hi`/`pcadd_lo12` pairing labels, and helper-generated expansions like `li.w`/`li.d`.
  - Fixup/reloc emission: `append_fixp_and_insn`, `loongarch_force_relocation`, `md_apply_fix`, `tc_gen_reloc`, `loongarch_md_finish`, plus uleb128 relocation insertion for relaxation-safe debug data.
  - Relaxation: relaxable branches are emitted pessimistically and converted later by `loongarch_relax_frag`, `loongarch_convert_frag_branch`; `.align` in code sections can become `R_LARCH_ALIGN`-based relaxable padding via `loongarch_frag_align_code` and `loongarch_convert_frag_align`.
  - Debug/CFI: `loongarch_cfi_frame_initial_instructions`, register-to-DWARF conversion, `loongarch_pre_output_hook` emits `BFD_RELOC_LARCH_CFA` fixups for relaxed CFA advances.
- Dependencies: LoongArch lexer/opcode/BFD helpers, ELF flag definitions, GAS frags/fixups, DWARF frame generation, hash tables, and many relocation constants from `bfd/elfxx-loongarch.h`.
- Integration role: this backend is deeply relaxation-aware and pushes many address computations to the linker. It owns both user-facing assembly syntax and back-end relocation policy for code, TLS, alignment, CFA, and uleb128 debug expressions.
- Risks:
  - High complexity around relaxation and relocation rewriting, especially in `md_apply_fix`, which clones fixups and rewrites generic relocs into LoongArch-specific ADD/SUB/PCREL forms.
  - Macro expansion state (`expand_from_macro`, `pcadd_hi`) affects warning suppression and relax reloc emission.
  - Some helpers hard-fail on unsupported patterns rather than degrading gracefully.
  - Correctness depends on consistent section/frag boundaries; the code deliberately forces new frags after relaxable constructs to avoid stale static offsets.
- Study notes: the highest-value reading order is `loongarch_after_parse_args` -> operand parser helper -> `get_loongarch_opcode` -> `loongarch_assemble_INSNs` -> `append_fixp_and_insn` -> `md_apply_fix` -> relaxation/alignment conversion functions. This file is the main logic center for the target.

## `sources/binutils-gdb/gas/config/tc-loongarch.h`
- Purpose: target hook header for LoongArch, configuring GAS for relaxation-heavy ELF assembly.
- Important configuration: little-endian, target arch `bfd_arch_loongarch`, target mach from `loongarch_mach()`, dynamic target format, `REPEAT_CONS_EXPRESSIONS`, `WORKING_DOT_WORD`, object attributes v1 support.
- Important hooks:
  - lifecycle: `md_after_parse_args`, `md_begin`-adjacent pseudo insertion, `md_end`, `md_finish`, `md_pre_output_hook`, ELF final processing.
  - relaxation/alignment: `md_relax_frag`, custom `md_do_align`, `HANDLE_ALIGN`, `TC_LINKRELAX_FIXUP`, `MAX_MEM_FOR_RS_ALIGN_CODE`.
  - relocation policy: `tc_fix_adjustable(fixp) 0`, `md_allow_local_subtract 0`, `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_LOCAL`, `TC_FORCE_RELOCATION_SUB_SAME`, `TC_FORCE_RELOCATION_LOCAL 1`, `TC_VALIDATE_FIX_SUB 1`.
  - DWARF/CFI: fixed-advance-pc use, target CFI init, custom DWARF register parsing.
- Important types: `reloc_info` carries reloc code plus `expressionS`; `MAX_RELOC_NUMBER_A_INSN` is 20.
- Dependencies: tightly coupled to the substantial logic in `tc-loongarch.c`, especially relaxation and relocation rewriting.
- Integration role: encodes the target’s fundamental design choice: do not let GAS resolve much locally when linker relaxation may change layout.
- Risks: many defaults are intentionally conservative, pushing work to the linker; mixing relax/norelax objects is explicitly called out as problematic for some debug/eh cases.
- Study notes: this header explains the backend’s philosophy better than the C file does: preserve relocations, disable local subtraction resolution, and make alignment/CFI/linkrelax cooperation first-class.
