## `sources/binutils-gdb/gas/config/tc-score.c`
Purpose: GAS target backend for Score, with this file acting as the shared front door plus the full Score3 implementation. It `#include`s `tc-score7.c`, then dispatches most public hooks (`md_assemble`, `md_apply_fix`, `md_begin`, pseudo-op handlers, relax/fixup hooks) to either `s3_*` or `s7_*` depending on global arch selection (`score3`/`score7`).

Important symbols/configuration:
- CLI and pseudo-op surface:
  - `md_pseudo_table` defines assembler directives like `.text`, `.rdata`, `.sdata`, `.ent`, `.frame`, `.mask`, `.set`, `.cpload`, `.cprestore`, `.gpword`, `.cpadd`, `.lcomm`.
  - `md_longopts`/`md_shortopts` expose arch/endian/optimization/PIC knobs: `-EB`, `-EL`, `-SCORE3`, `-SCORE5`, `-SCORE5U`, `-SCORE7`, `-march=...`, `-KPIC`, `-O0`, `-G`, `-FIXDD`, `-NWARN`.
  - `score_set_mach` and `md_parse_option` select Score3 vs Score7 pipelines and feature flags.
- Core per-instruction state:
  - `struct s3_score_it s3_inst` holds parsed opcode bits, relax form, reloc info, error text, dependency register, and source string.
  - `struct s3_asm_opcode` plus `s3_score_insns[]` / `s3_score_ldst_insns[]` define the ISA encoding table and bind each mnemonic to a parser/emitter callback.
- Parsing/encoding helpers:
  - Register parsing: `s3_score_reg_parse`, `s3_reg_required_here`, `s3_reglow_required_here`.
  - Expression/immediate parsing: `s3_my_get_expression`, `s3_validate_immediate`, `s3_data_op2`, `s3_exp_ldst_offset`.
  - Instruction family handlers: `s3_do_*` functions for ALU, branches, loads/stores, coprocessor ops, DSP, 16-bit, 48-bit, and macro-expansions.
- Relaxation and frag handling:
  - `s3_gen_insn_frag`, `s3_build_relax_frag`, `s3_relax_frag`, `s3_convert_frag`.
  - `s3_RELAX_ENCODE(...)` packs old/new size, type, reloc slots, and optimization flag into `fr_subtype`.
  - Multiple relax patterns exist: 32->16 compression, `bcmp` -> `cmp! + beq/bne`, GP/PIC alternative sequences.
- Relocation/fixup path:
  - `s3_fix_new_score`, `s3_validate_fix`, `s3_apply_fix`, `s3_gen_reloc`, `s3_force_relocation`, `s3_fix_adjustable`.
  - Handles Score-specific relocations such as `BFD_RELOC_SCORE_BRANCH`, `...JMP`, `...BCMP`, `...GPREL15`, `...GOT15`, `...GOT_LO16`, `...CALL15`, `...IMM30`, `...IMM32`.
- ABI-ish procedure metadata:
  - `.ent/.frame/.mask/.end` populate `s3_cur_proc` and emit `.pdr` records in `s3_s_score_end`.

Dependencies/integration role:
- Tied deeply to GAS internals: `fragS`, `fixS`, `expressionS`, `subseg_new`, `frag_var`, `fix_new_exp`, `dwarf2_emit_insn`, symbol APIs, and parser globals like `input_line_pointer`.
- Tied to BFD/ELF: relocation enums, `bfd_set_arch_mach`, `elf_elfheader(...)->e_flags`, section flags, target flavor/endian handling.
- Depends on `tc-score7.c` for Score7 implementation and shared globals like `score3`, `score7`, `s7_*`.
- Acts as the architecture-specific implementation behind the generic GAS hooks declared in `tc-score.h`.

Risks:
- Very stateful: many parsers mutate global `s3_inst`, `input_line_pointer`, `frag_now`, dependency vectors, and global mode flags; correctness depends on strict call ordering.
- Macro expansion and relaxation are intertwined. A bug in `fr_opcode`/`fr_fix` handling can silently misplace relocations or wrong-size encodings.
- Immediate validation is complex and partly duplicated by “hex-adjusted” range-table indexing (`data_type += 24`), which is brittle.
- PIC/GP behavior is nuanced: `-KPIC` explicitly disables Score3 PIC, forces Score7 PIC, and zeros both GP sizes; easy place for surprising mode interactions.
- Dependency fixing inserts `nop!`/`pflush` during assembly, changing emitted code shape based on options.
- The file mixes parsing, instruction selection, relocation policy, ABI directives, and final ELF flagging in one unit; changes are high blast-radius.

Study notes:
- Best entry path: `md_assemble` -> `s3_assemble` -> `s3_parse_*` -> `s3_do_*` -> `s3_gen_insn_frag` -> relax/fixup hooks.
- For opcode behavior, read `s3_score_insns[]` together with the corresponding `s3_do_*` function.
- For linker-visible output, focus on `s3_apply_fix`, `s3_gen_reloc`, and `s3_elf_final_processing`.
- For ABI metadata, inspect `.ent/.frame/.mask/.end` flow and `.pdr` emission.
- For compression/relaxation, track `relax_inst`, `relax_size`, `fr_subtype`, `fr_opcode`, and `fx_where` adjustments carefully.

## `sources/binutils-gdb/gas/config/tc-score.h`
Purpose: target glue header that registers Score-specific behavior with GAS through preprocessor hooks and target constants.

Important symbols/configuration:
- Target identity:
  - `TARGET_ARCH bfd_arch_score`
  - `TARGET_FORMAT (target_big_endian ? "elf32-bigscore" : "elf32-littlescore")`
- GAS capability flags:
  - `WORKING_DOT_WORD`, `DIFF_EXPR_OK`, `RELOC_EXPANSION_POSSIBLE`
  - `MAX_RELOC_EXPANSION 2`
  - `MAX_MEM_FOR_RS_ALIGN_CODE(p2align, max) (3 + 4)` for alignment relaxation budgeting.
- Hook bindings:
  - `md_relax_frag` -> `score_relax_frag`
  - `TC_VALIDATE_FIX` -> `score_validate_fix`
  - `TC_FORCE_RELOCATION` -> `score_force_relocation`
  - `tc_fix_adjustable` -> `score_fix_adjustable`
  - `elf_tc_final_processing` -> `score_elf_final_processing`
- Fragment-private data:
  - `struct score_tc_frag_data { unsigned int is_insn; struct fix *fixp; }`
  - `TC_FRAG_TYPE` and `TC_FRAG_INIT` attach instruction-ness and first fix pointer to frags.
- GOT symbol naming differs by object format:
  - `GLOBAL_OFFSET_TABLE_NAME` is `_GLOBAL_OFFSET_TABLE_` for ELF, `__GLOBAL_OFFSET_TABLE_` otherwise.

Dependencies/integration role:
- Bridges GAS core to the Score backend implemented in `tc-score.c`/`tc-score7.c`.
- Assumes GAS/BFD types like `asection`, `fragS`, `fix`, and ELF integration macros are available from surrounding assembler headers.

Risks:
- Hook macros define core assembler behavior; wrong bindings would break relaxation, fixup validation, or ELF finalization globally for the target.
- `TC_FRAG_INIT` infers instruction frags from `fr_type == rs_machine_dependent`; backend logic depends on that convention remaining true.

Study notes:
- Read this file first to understand which GAS extension points the backend overrides.
- `TC_FRAG_TYPE` is important context for `tc-score.c` frag conversion logic, especially `is_insn` and chained `fixp` handling.
