# Research: sources/binutils-gdb/gas/config/tc-score7.c

Source group: `group-000199-a5635d593be2`
Grouped report: `Docs/researches/groups/group-000199-a5635d593be2_research.md`

## `sources/binutils-gdb/gas/config/tc-score7.c`

Implements the GNU `gas` machine-dependent backend for the Score7 ISA. The file owns instruction parsing, pseudo-instruction expansion, register/immediate validation, frag/relax generation, relocation emission, PIC handling, section/directive support, and simple pipeline hazard handling. It is the central assembler frontend for Score7 syntax to object-code encoding.

Important symbols and configuration:
- Global assembler state is carried in `s7_inst` (`struct s7_score_it`), which holds the current instruction text, encoded bits, relax alternative, operand relocation, parsed dependency register, and error state.
- ISA/config toggles include `s7_score_pic` (`s7_NO_PIC`/`s7_PIC`), `s7_g_opt` (instruction relaxation enabled), `s7_nor1` (warn on temporary register `r1`), `s7_fix_data_dependency`, `s7_warn_fix_data_dependency`, `s7_university_version`, `s7_vector_size`, and `s7_score7d`.
- Instruction metadata is table-driven through `s7_score_insns[]` and `s7_score_ldst_insns[]`: mnemonic, opcode, mask, relax opcode, operand type, and parser callback.
- Register/name lookup is table-backed via `s7_score_rn_table`, `s7_score_srn_table`, `s7_score_crn_table`, wrapped by `s7_all_reg_maps[]` and hash tables built at startup.
- Immediate validation is centralized in `s7_score_df_range[]`, `s7_validate_immediate`, and `s7_validate_immediate_align`; the code also uses a `data_type += 24` convention to switch to alternate hex-oriented range handling, which is compact but brittle.
- Dependency modeling is encoded in `s7_insn_to_dependency_table[]`, `s7_data_dependency_table[]`, and the rolling `s7_dependency_vector[]`.

Dependencies and integration role:
- Depends directly on GAS core APIs from `as.h`, `subsegs.h`, expression parsing, frag/fix machinery, symbol handling, and BFD relocation/section interfaces.
- Uses Score opcode/type definitions from `opcode/score-inst.h` and ELF Score constants from `elf/score.h`; when building ELF it also emits DWARF instruction boundaries through `dwarf2_emit_insn`.
- `s7_begin`, `s7_assemble`, `s7_operand`, `s7_atof`, `s7_frag_check`, `s7_validate_fix`, `s7_force_relocation`, `s7_fix_adjustable`, `s7_estimate_size_before_relax`, `s7_relax_frag`, `s7_convert_frag`, `s7_apply_fix`, `s7_gen_reloc`, `s7_section_align`, and `s7_elf_final_processing` are the core GAS hook surface.
- Directive handlers such as `s7_s_score_set`, `s7_s_score_ent`, `s7_s_score_end`, `s7_s_score_frame`, `s7_s_score_cpload`, `s7_s_score_cprestore`, `s7_s_score_gpword`, `s7_s_score_cpadd`, `s7_s_score_lcomm`, and section helpers integrate Score-specific assembly syntax with standard GAS parsing.

Behavioral structure:
- Parsing is callback-based: `s7_parse_16_32_inst` resolves a mnemonic from the opcode hash, initializes `s7_inst`, and delegates operand parsing to helpers like `s7_do_rdrsrs`, `s7_do_ldst_insn`, `s7_do_branch`, etc.
- Macro instructions (`li`, `la`, `mul`/`div` family, label-based loads/stores) are expanded by emitting one or more real instructions via recursive `s7_append_insn` calls; macro suppression uses `s7_inst.bwarn = -1`.
- Instruction relaxation is pervasive: many 32-bit forms precompute 16-bit alternates, and frag subtypes encode old/new sizes plus auxiliary flags with `s7_RELAX_ENCODE`. `s7_relax_frag` decides final size/alignment based on neighboring frags and branch reachability.
- PIC support is nontrivial: `la`, `lw_pic`, `.cpload`, `.cprestore`, `.gpword`, and related helpers synthesize GOT/GP-relative sequences and emit Score-specific relocations such as `BFD_RELOC_SCORE_GOT15`, `..._GOT_LO16`, `..._CALL15`, and `BFD_RELOC_GPREL32`.
- Data dependency handling is assembler-enforced/assisted: `s7_handle_dependency` tracks recent instructions, warns/errors on hazard patterns, and can auto-insert `nop!` or `pflush` when `fixdd` is enabled.

Risks and sharp edges:
- The file is heavily stateful and string-driven; most helpers mutate shared globals (`s7_inst`, parser flags, dependency vector), so control flow is fragile and hard to reason about.
- Operand parsing relies on manual pointer walking and ad hoc string slicing; malformed input paths are numerous, and error reporting correctness depends on careful restoration of parser pointers.
- Relaxation logic is dense and coupled to alignment, neighboring frags, and reloc state. Bugs here would likely surface as silent mis-encodings rather than parse failures.
- PIC and GP-relax logic depends on symbol classification (`s7_nopic_need_relax`, `s7_pic_need_relax`) and section identity; incorrect local/external decisions could change emitted instruction count and reloc forms.
- `s7_do_branch` seeds 16-bit branch relaxation optimistically using an `abs_value` local that remains zero here; the real distance check is deferred to `s7_b32_relax_to_b16`, so understanding branch size decisions requires reading both paths together.
- The `.end` handling uses sentinel “uninitialized” magic values (`0xdeadbeaf`/`0xdeafbeaf`) and an `if (...); else ...` pattern that is easy to misread during maintenance.

Study notes:
- Best entry points: `s7_begin` for initialization, `s7_assemble` for top-level flow, `s7_parse_16_32_inst` for mnemonic dispatch, `s7_gen_insn_frag`/`s7_build_relax_frag` for emission, and `s7_apply_fix` for relocation patch semantics.
- To understand one instruction class, trace its table entry in `s7_score_insns[]` to the parser callback, then inspect how `instruction`, `relax_inst`, `reloc`, and `size` are filled.
- For label/materialization behavior, compare `s7_do_macro_la_rdi32`, `s7_build_la_pic`, `s7_do_macro_ldst_label`, and `s7_build_lwst_pic`.
- For backend ABI/object output behavior, focus on `.ent`/`.frame`/`.end`, `.pdr` emission, ELF `e_flags` updates in `s7_elf_final_processing`, and relocation generation in `s7_gen_reloc`.
