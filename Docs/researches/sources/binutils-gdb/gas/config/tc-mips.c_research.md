# Research: sources/binutils-gdb/gas/config/tc-mips.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/config/tc-mips.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-mips.c/chunk-97379d2205f4-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-mips.c/chunk-97379d2205f4-00002-of-00003_research.md` |
| 3 | 524288-608700 | `Docs/researches/chunks/sources/binutils-gdb/gas/config/tc-mips.c/chunk-97379d2205f4-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-97379d2205f4-00001-of-00003`

## `sources/binutils-gdb/gas/config/tc-mips.c`

Partial view of the GAS MIPS target backend. This chunk sets up most of the assembler’s target-specific state machine: ISA/ABI/ASE selection, register naming, pseudo-ops, opcode-table validation, operand parsing, hazard scheduling, branch relaxation, relocation classification, and instruction emission.

**Purpose**
This file is the MIPS-specific implementation behind generic GAS hooks such as `md_begin`, `md_assemble`, `mips_target_format`, `mips_address_bytes`, and pseudo-op registration. It translates textual MIPS/MIPS16/microMIPS assembly into encoded instructions plus BFD fixups/relocs, while also enforcing ABI/ISA constraints and inserting or transforming instructions for delay slots and CPU errata.

**Important symbols and configuration**
`struct mips_set_options` is the central configuration record. `file_mips_opts` holds module-level defaults/inferred settings; `mips_opts` is the live `.set`-mutable state. Key fields include `isa`, `ase`, `mips16`, `micromips`, `gp`, `fp`, `arch`, `soft_float`, `single_float`, `oddspreg`, `insn32`, and `noreorder`.  
ABI and PIC policy are tracked by `mips_abi`, `mips_pic`, `mips_abicalls`, `mips_in_shared`, `mips_big_got`, `mips_nan2008`, and helper macros like `HAVE_NEWABI`, `HAVE_64BIT_ADDRESSES`, `HAVE_32BIT_SYMBOLS`, `ISA_HAS_*`, `ABI_NEEDS_*`.  
Instruction state is represented by `struct mips_cl_insn`, `history[]`, `nop_insn`/`mips16_nop_insn`/`micromips_nop*`, and relax bookkeeping in `mips_relax` plus `mips_macro_warning`.  
Parsing and validation rely on `struct mips_operand_token`, `match_*` helpers, `validate_mips*_insn`, and opcode hashes `op_hash`, `mips16_op_hash`, `micromips_op_hash`.  
Assembler-facing configuration tables are `md_longopts`, `mips_ases[]`, `mips_pseudo_table`, and `mips_nonecoff_pseudo_table`.

**Dependencies**
The file depends heavily on GAS and BFD internals: `as.h`, `subsegs.h`, `dwarf2dbg.h`, `dw2gencfi.h`, `obj-elf.h`, `ecoff.h`, `elf/mips.h`, and especially `opcode/mips.h` for opcode tables, operand descriptors, decode helpers, and instruction property bits like `INSN_*` / `INSN2_*`. It also uses symbol/frag/fixup APIs (`symbol_new`, `frag_more`, `frag_var`, `fix_new_exp`, `bfd_reloc_type_lookup`, etc.), so it sits directly on GAS’s object emission path rather than being a pure parser.

**Integration role**
Startup flows through `md_begin`, which validates opcode tables, builds mnemonic hash tables, installs register symbols, initializes `.reginfo` / `.MIPS.options` / `.MIPS.abiflags` / `.pdr` sections, and seeds architectural defaults.  
Deferred option inference happens in `file_mips_check_options`, which resolves GP/FP register widths, default ASE enablement, compression modes, NaN mode, and final consistency checks.  
Per instruction, `md_assemble` dispatches to `mips_ip` or `mips16_ip`, then either emits the real instruction or expands macros through `macro`/`mips16_macro`. Final placement goes through `append_insn`, which handles fixups, optional branch relaxation, delay-slot filling, instruction swapping, NOP insertion, label marking for compressed ISAs, register-mask accumulation, and errata workarounds.

**Risks and sharp edges visible here**
The backend is highly stateful: many globals (`mips_opts`, `history`, `prev_nop_frag`, `offset_expr`, `offset_reloc`, relax state) must stay coherent across parsing, macro expansion, and frag emission. Small ordering bugs can misencode output.  
ABI/ISA/ASE interactions are dense and partly inferred late; e.g. FP ABI, `oddspreg`, R6 restrictions, and implicit ASE enablement depend on combined option state. That makes behavior sensitive to directive order.  
Relaxation encodings use packed bitfields in `fr_subtype` (`RELAX_*` macros). This is compact but brittle and hard to audit.  
Hazard handling mixes architectural rules, assembler scheduling policy, and CPU-specific errata (`vr4120`, `vr4130`, `24k`, `rm7000`, `loongson2f`, `loongson3`, `r5900`). Correctness depends on long chains of instruction-property predicates.  
`struct mips_cl_insn` stores `label[16]` and `target[16]`; names are copied with `strncpy(..., 15)`, so long symbol names are truncated in this tracking path. That looks intentional for internal heuristics, but it creates collision risk in errata logic that compares stored label strings.

**Study notes**
A good reading path is: `md_begin` -> `file_mips_check_options` -> `md_assemble` -> `match_insn` / token parsing -> `append_insn`. That covers initialization, parsing, validation, relocation choice, and final emission.  
For semantics, pair this file with `opcode/mips.h` and the opcode tables it references (`mips_opcodes`, `mips16_opcodes`, `micromips_opcodes`), because most legality checks and hazard properties come from opcode metadata rather than hardcoded instruction names.  
This chunk ends at the start of `match_mips16_insn`, so later MIPS16-specific matching, macro expansion details, fixup application, and pseudo-op implementations are not yet visible.

### Chunk 2: `chunk-97379d2205f4-00002-of-00003`

## `sources/binutils-gdb/gas/config/tc-mips.c` (chunk 2/3)

Purpose: this chunk is the core of MIPS GAS instruction matching, pseudo-instruction expansion, relocation parsing/application, and directive/option handling. It covers both classic MIPS and compressed modes (`mips16`, `microMIPS`), with heavy attention to PIC, ABI, instruction-size relaxation, and linker-visible relocation behavior.

Important symbols and configuration:
- Matching/parse path:
  `match_insns`, `match_mips16_insns`, `match_invalid_for_isa`, `mips_lookup_insn`, `mips_ip`, `mips16_ip`.
  These choose opcode variants by ISA, instruction size, delay-slot legality, and optional relaxed matching.
- Macro emission path:
  `macro_start`, `macro_end`, `macro_build`, `mips16_macro_build`, `macro_build_jalr`, `macro_build_lui`, `load_register`, `load_address`, `move_register`, plus the large `macro` and `mips16_macro` switch dispatchers.
  This is where assembler “macros” become real instruction sequences.
- Relocation/immediate helpers:
  `macro_read_relocs`, `mips16_immed_extend`, `mips16_immed_operand`, `mips16_immed_in_range_p`, `mips16_immed`, `parse_relocation`, `my_getSmallExpression`, `mips_op_for_relocation`.
  The `%lo/%hi/%got/...` operator tables are explicit in `mips_percent_op` and `mips16_percent_op`.
- Fixup/relaxation path:
  `mips_frob_file`, `mips_force_relocation`, `mips_force_relocation_abs`, `md_apply_fix`, `md_pcrel_from`, branch/jump validators like `fix_bad_cross_mode_jump_p`, `fix_bad_cross_mode_branch_p`, `fix_validate_branch`.
- Option/directive handling:
  `md_parse_option`, `mips_after_parse_args`, `s_mipsset`, `s_module`, `s_option`, `s_align`, `s_change_section`, `.cpload/.cpsetup/.cprestore/.cpreturn`, `.gpword/.gpdword/.ehword`, `.nan`, `.insn`, `.weakext`, `.globl`.

Dependencies and integration role:
- Depends heavily on BFD relocation enums and lookup (`bfd_reloc_code_real_type`, `bfd_reloc_type_lookup`), symbol/section APIs (`S_GET_*`, `bfd_is_*_section`), frag/fixup machinery (`frag_*`, `fix_new_exp`, `fixS`), and opcode tables/hash tables (`op_hash`, `micromips_op_hash`, `mips16_op_hash`).
- Integrates assembler front-end parsing with back-end object emission: parsed operands become `expressionS` plus relocation arrays, then either immediate bits are resolved locally or fixups are emitted for the linker.
- Maintains global assembler state through `mips_opts`, `file_mips_opts`, `forced_insn_length`, PIC mode flags, `$gp`/`$at` policies, relaxation state, and delay-slot history.

Behavioral highlights:
- Instruction matching is variant-aware: same mnemonic can have multiple opcode entries, filtered by ISA, size, and delay-slot constraints before operand matching.
- Macro expansion is not just syntactic sugar; it performs target-aware code generation for:
  arithmetic with large immediates, comparisons, branches, rotate emulation, loads/stores with oversized offsets, `la/dla/lca`, PIC call sequences, unaligned accesses, and floating-point literal loads.
- PIC handling is split across `NO_PIC`, `SVR4_PIC`, `VXWORKS_PIC`, `HAVE_NEWABI`, and `mips_big_got`, producing materially different instruction sequences and relocations.
- MIPS16/microMIPS support is pervasive:
  instruction-size overrides, compressed-ISA-specific relocations, cross-mode branch/jump checks, and automatic insertion of `MIPS16_EXTEND` when immediates do not fit.
- `mips_frob_file` reorders unmatched HI/GOT relocations so they precede matching LO relocations, which is critical for later relocation processing.

Risks and tricky areas:
- The giant `macro` switch is highly stateful and difficult to reason about: many cases mutate globals like `imm_expr`, `offset_expr`, `offset_reloc`, `used_at`, and depend on prior history/delay-slot state.
- `$at` usage is a constant hazard. Many expansions silently need `AT`; correctness depends on tracking `used_at` and emitting `.set noat` diagnostics.
- PIC/local-vs-external symbol decisions (`nopic_need_relax`, `pic_need_relax`) directly change emitted relocation classes and instruction count; mistakes here can cause subtle linker/runtime failures.
- Cross-mode validation is strict and ABI-visible: branches/jumps between MIPS, MIPS16, and microMIPS are checked for legality, JALX convertibility, and alignment.
- Relaxation and delay-slot warnings are intertwined. `macro_start/end` records alternative expansion sizes so the assembler can warn when a macro breaks delay-slot constraints.
- `md_apply_fix` mixes local resolution with mandatory linker-preserved relocations; wrong `fx_done` decisions would either over-resolve or drop needed relocations.
- The visible tail of `mips16_extended_frag` shows size relaxation depends on symbol section, relocation-forcing rules, and PC-relative base rules; this area is prone to oscillation, and the code explicitly guards against infinite shrink/extend loops.

Study notes:
- Read this chunk as a pipeline:
  mnemonic lookup -> operand tokenization -> opcode variant match -> macro expansion or raw insn build -> relocation/fixup creation -> final fixup validation/application.
- The fastest way to understand behavior is by mode split:
  plain MIPS vs `microMIPS` vs `mips16`, then PIC vs non-PIC, then small GOT vs big GOT, then NewABI vs old ABI.
- The format strings passed to `macro_build` are a local DSL for operand encoding and relocation attachment; understanding those is key to following expansion logic.
- Relocation operator tables are a compact map of the ABI surface this file exposes to assembly syntax.
- The branch/jump fixup validators are worth special attention because they encode linker contracts, ISA-mode tagging rules, and alignment requirements, not just assembler-side checks.

### Chunk 3: `chunk-97379d2205f4-00003-of-00003`

## `sources/binutils-gdb/gas/config/tc-mips.c`

Partial-view notes for the late-stage MIPS GAS backend: this chunk covers branch/macro relaxation, relocation emission, ELF metadata finalization, directive handling, CPU option parsing, and DWARF/CFI hooks. The dominant role is turning already-parsed MIPS/MIPS16/microMIPS instructions plus `fragS`/`fixS` state into final instruction bytes, relocations, and ELF ABI flags.

**Purpose**
- Implements size estimation and relaxation for normal MIPS branches, MIPS16 fragments, and microMIPS 16/32-bit branches.
- Decides whether fixups can become section-relative (`mips_fix_adjustable`) and translates assembler fixups into BFD relocations (`tc_gen_reloc`).
- Finalizes machine-dependent frags into concrete instruction sequences (`md_convert_frag`), including long-branch expansion and PIC/non-PIC jump synthesis.
- Records label/procedure metadata, emits `.pdr` state, fills `.MIPS.abiflags` / reginfo, and exposes command-line CPU/ASE usage text.

**Important symbols and configuration**
- Relaxation core:
  - `mips16_macro_frag`, `relaxed_branch_length`, `relaxed_micromips_32bit_branch_length`, `relaxed_micromips_16bit_branch_length`
  - `md_estimate_size_before_relax`, `mips_relax_frag`, `md_convert_frag`
- Relocation decisions:
  - `mips_fix_adjustable` contains many ABI/linker compatibility rules for LO16, JALR, limited PC-relative, MIPS16, and microMIPS relocations.
  - `tc_gen_reloc` converts `fixS` into `arelent`, including PC-relative addend rewriting and old-ABI vtable special handling.
- ELF/ABI finalization:
  - `mips_convert_ase_flags`, `mips_elf_final_processing`, `mips_md_finish`, `mips_cfi_reloc_for_encoding`
- Directive/procedure state:
  - `procS`, `cur_proc`, `s_mips_file`, `s_mips_loc`, `s_mips_ent`, `s_mips_end`, `s_mips_frame`, `s_mips_mask`
- CPU/option handling:
  - `mips_cpu_info_table`, `mips_parse_cpu`, `mips_cpu_info_from_isa`, `mips_cpu_info_from_arch`, `md_show_usage`
- Key global config inputs used throughout:
  - `mips_opts`, `file_mips_opts`, `mips_pic`, `mips_abi`, `file_ase_mips16`, `file_ase_micromips`, `mips_nan2008`, `mips_any_noreorder`
  - subtype bit macros like `RELAX_BRANCH_*`, `RELAX_MIPS16_*`, `RELAX_MICROMIPS_*`

**Dependencies**
- Heavy dependence on GAS internals: `fragS`, `fixS`, `symbolS`, `segT`, `asection`, `notes_alloc`, `fix_new`, `emit_expr`, `record_alignment`, `subseg_set`.
- Heavy dependence on BFD/ELF interfaces: `bfd_reloc_type_lookup`, `bfd_get_reloc_code_name`, `bfd_mips_elf_swap_abiflags_v0_out`, `bfd_mips_elf32_swap_reginfo_out`, `bfd_elf_add_obj_attr_int`, `elf_elfheader`.
- Depends on MIPS-specific helpers/macros not shown here: compressed instruction readers/writers, MIPS16 immediate encoders, CPU/register lookup, ISA/ASE predicates, relocation classifiers such as `jalr_reloc_p`, `jmp_reloc_p`, `limited_pcrel_reloc_p`.

**Integration role**
- This is the backend handoff point between parsed assembly and object emission.
- `md_estimate_size_before_relax` and `mips_relax_frag` participate in GAS’s relaxation loop; `md_convert_frag` materializes the chosen encoding after sizes stabilize.
- `mips_fix_adjustable` and `tc_gen_reloc` shape linker-visible relocation behavior, especially for MIPS16/microMIPS mode tracking and stub generation.
- `mips_elf_final_processing` and `mips_md_finish` serialize backend state into ELF headers, attributes, ABI flags, reg masks, and final diagnostics.
- Directive handlers connect user assembly directives (`.ent`, `.end`, `.frame`, `.mask`, `.file`, `.loc`) to debug/procedure metadata.

**Behavioral highlights**
- Out-of-range branches are expanded differently for:
  - plain MIPS: branch inversion + jump/jal or GOT load + `jalr/jr`
  - microMIPS: 16-bit to 32-bit promotion first, then inversion + jump/jal/jr sequences with compact/delay-slot handling
  - MIPS16: extended encoding vs macro expansion chosen dynamically
- The code intentionally avoids some relaxation-state mutations during estimation to prevent infinite loops.
- Relocation adjustability is intentionally conservative for mergeable sections, in-place addends, R6 linker relaxations, MIPS16 function stubs, and microMIPS/MIPS16 mode-sensitive jump/branch relocs.
- ELF ABI flag generation derives ISA level/revision, FPR/GPR sizes, ASE bitset, ABI flags, odd single-precision register use, PIC flags, NaN encoding, and FP ABI attributes.

**Risks**
- Subtype-flag logic is dense and stateful; correctness depends on many packed-bit invariants across estimation, relaxation, and emission.
- Branch expansion code hardcodes opcode bit patterns and delay-slot sizes; ISA extension mistakes here can silently emit wrong control flow.
- `mips_fix_adjustable` encodes linker-behavior assumptions and backward-compatibility constraints; changes are high-risk for relocation semantics.
- MIPS16/microMIPS mode handling is fragile: odd-address compressed labels, ISA-bit inclusion, and JAL/JALX or stub behavior all affect debugger/linker correctness.
- `mips_cpu_info_table` must stay in GCC-compatible order, and matching behavior is intentionally loose; edits can change long-standing CLI compatibility.
- `get_number` is a small bespoke parser with limited error handling and debug-style `printf`, worth scrutiny if touched.

**Study notes**
- Best reading path is:
  1. `md_estimate_size_before_relax`
  2. `mips_relax_frag`
  3. `md_convert_frag`
  4. `mips_fix_adjustable` / `tc_gen_reloc`
  5. `mips_elf_final_processing` / `mips_md_finish`
- Track the three encoding families separately: normal MIPS, MIPS16, microMIPS. Their relaxation and relocation rules differ materially.
- When auditing bugs, inspect subtype encodings first; most decisions here are driven by `fr_subtype` bitfields rather than instruction decoding alone.
- The CPU table and `md_show_usage` are user-interface coupled: adding CPUs requires updating both recognition and help text visible in this chunk.
