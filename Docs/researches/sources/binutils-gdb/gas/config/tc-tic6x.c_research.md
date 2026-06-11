# Research: sources/binutils-gdb/gas/config/tc-tic6x.c

Source group: `group-000203-ef17a0915e82`
Grouped report: `Docs/researches/groups/group-000203-ef17a0915e82_research.md`

## `sources/binutils-gdb/gas/config/tc-tic6x.c`

Purpose: TI C6X GAS backend implementation. It owns target option parsing, pseudo-ops, operand parsing, opcode selection/encoding, relocation creation/application, section alignment behavior, and DWARF/ABI unwind table generation for C6X ELF.

- Important symbols/config:
  - Global target state: `tic6x_arch_enable`, `tic6x_features`, `tic6x_arch_attribute`, `tic6x_num_registers`, `tic6x_predicate_a0`, `tic6x_can_cross_fp_boundary`, `tic6x_compact_insns`, `tic6x_generate_rela`, `tic6x_dsbt`, `tic6x_pid`, `tic6x_pic`.
  - CLI handling: `md_parse_option`, `md_show_usage`, `tic6x_after_parse_args`; `.arch` shares the same architecture-selection path via `tic6x_use_arch`.
  - Pseudo-ops: `.arch`, `.c6xabi_attribute`, `.nocmp`, `.scomm`, `.ehtype`, unwind directives `.endp`, `.handlerdata`, `.personalityindex`, `.personality`, `.cantunwind`.
  - Instruction parsing/encoding pipeline: `tic6x_parse_operand`, `tic6x_operand_matches_form`, `tic6x_try_encode`, `md_assemble`.
  - Relocation/operator support: `tic6x_parse_name` recognizes `$DSBT_INDEX`, `$GOT`, `$DPR_*`, `$PCR_OFFSET`; `tic6x_fix_new_exp`, `md_apply_fix`, `tc_gen_reloc` map expressions to C6000 relocation types.
  - Unwind generation: `tic6x_cfi_startproc`, `tic6x_cfi_endproc`, `tic6x_output_unwinding`, `tic6x_output_exidx_entry`.

- Dependencies:
  - GAS core APIs from `as.h`, fragment/fixup APIs, expression parser, pseudo-op machinery.
  - DWARF CFI helpers from `dwarf2dbg.h` and `dw2gencfi.h`.
  - C6X ISA/ABI metadata from `opcode/tic6x.h`, `elf/tic6x.h`, `elf32-tic6x.h`.
  - BFD relocation/section APIs for arch selection, section flags, ELF attributes, and emitted relocations.

- Integration role:
  - This is the executable backend logic behind `tc-tic6x.h` hooks.
  - It stores per-segment state in `seg_info(...)->tc_segment_info_data` for execute packets, labels, SPLOOP tracking, SPMASK state, and unwind bookkeeping.
  - `md_finish` performs a whole-section pass (`tic6x_adjust_section`) to retrofit alignment by inserting parallel NOPs, then converts machine-dependent frags to standard ones.

- Risks:
  - Many invariants use `abort()`, so opcode-table/format mismatches or unexpected operand forms become hard failures, not recoverable diagnostics.
  - Alignment/NOP insertion is subtle and whole-section stateful; incorrect assumptions about code-only sections or fetch-packet boundaries could silently change scheduling/layout.
  - Relocation behavior depends on `fix_adda`, RELA-vs-REL mode, and custom PCR subtraction semantics; easy area for off-by-shift/addend bugs.
  - Unwind synthesis from CFI only handles recognized frame layouts; unusual epilogues or unsupported CFA instructions emit errors.

- Study notes:
  - Read `md_assemble` first; it shows the end-to-end assembler flow for one instruction.
  - Pair `tic6x_parse_operand` with `tic6x_operand_matches_form` and `tic6x_try_encode` to understand syntax vs semantic matching vs bit encoding.
  - For exception handling, follow `tic6x_cfi_endproc -> tic6x_output_unwinding -> tic6x_output_exidx_entry`.
