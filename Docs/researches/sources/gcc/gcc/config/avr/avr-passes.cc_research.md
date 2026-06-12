# Research: sources/gcc/gcc/config/avr/avr-passes.cc

## Purpose
This file implements AVR-specific RTL passes and helper transformations for GCC's 8-bit AVR backend. Its main role is to recover target-friendly instruction shapes after generic middle-end and reload phases have produced legal but suboptimal RTL. The pass set focuses on AVR addressing modes, byte-oriented shifts, switch lowering, conditional-branch simplification, ISR prologue eligibility, and late note/dataflow repair.

## Important APIs/Data Structures
- `rtl_opt_pass` subclasses define each AVR pass: `avr_pass_fuse_move`, `avr_pass_ifelse`, `avr_pass_casesi`, `avr_pass_fuse_add`, `avr_pass_2moves`, `avr_pass_split_nzb`, `avr_pass_split_after_peephole2`, `avr_pass_pre_proep`, and `avr_pass_recompute_notes`.
- `pass_data` instances describe scheduling and post-pass requirements. Several passes request `TODO_df_finish` and `TODO_df_verify`, which signals reliance on valid dataflow and note state after mutation.
- Helper emitters such as `emit_valid_insn`, `emit_valid_move_clobbercc`, `emit_move_ccc`, and `emit_move_ccc_after` centralize instruction emission and enforce recognizability.
- Local instruction descriptors inside `avr_pass_fuse_add` model patterns the pass can fuse:
  - `Ldi_Insn` for pointer-register constant loads.
  - `Add_Insn` for pointer-register `PLUS` with `CONST_INT`.
  - `Mem_Insn` for load/store operations using AVR pointer registers and auto-inc/auto-dec compatible addressing.
- `AVR_LdSt_Props` encodes target-specific addressing capabilities and volatile-ordering preferences, including differences between Xmega and non-Xmega cores and flash-vs-generic address spaces.
- Shift splitting helpers (`avr_shift_is_3op`, `avr_split_shift_p`, `avr_split_shift`, `avr_emit_shift`, and the `avr_split_shift{2,3,4}` workers) capture backend knowledge about when larger shifts can be decomposed into byte shifts plus residual bit shifts.
- Switch optimization helpers (`avr_is_casesi_sequence`, `avr_optimize_casesi`, `avr_casei_sequence_check_operands`) recognize `casesi`-generated RTL and rewrite it to use narrower original modes.
- CFG/RTL scanning helpers like `next_nondebug_insn_bb`, `prev_nondebug_insn_bb`, and `single_set_with_scratch` support localized pattern matching with target-specific assumptions.

## Control Flow
- The file starts with generic RTL helpers, register-mask utilities, and an `AVRasm` namespace used by move-fusion logic earlier in the file.
- Each pass is implemented as a small `rtl_opt_pass` class with an `execute` method:
  - `avr_pass_fuse_move` re-runs dataflow and delegates optimization to `bbinfo_t::optimize_one_function`.
  - `avr_pass_ifelse` scans the insn stream for pairs of compatible conditional branches, recognizes redundant comparisons, emits a shared compare plus two branches, then deletes the originals.
  - `avr_pass_casesi` walks basic blocks, recognizes the fixed five-insn `casesi` sequence plus its sign/zero extension, and rewrites range normalization and bounds checks in QI/HI mode before deleting intermediate SImode-specific insns.
  - `avr_pass_fuse_add` is the main address-mode recovery pass. It tracks prior `Ldi_Insn`, `Add_Insn`, and `Mem_Insn` objects per register within each basic block, then tries `fuse_ldi_add`, `fuse_add_add`, `fuse_add_mem`, and `fuse_mem_add` as it scans forward.
  - `avr_pass_2moves` looks for adjacent single-set moves where the temporary pseudo is used exactly once by the second move, then propagates the original source into the second insn and deletes the first.
  - `avr_pass_split_nzb` force-splits insns marked with `nzb = yes`; failure is treated as an internal compiler error.
  - `avr_pass_split_after_peephole2` runs `split_all_insns` when three-operand shift alternatives are enabled.
  - `avr_pass_pre_proep` performs a conservative whole-function scan before prologue/epilogue generation and sets `fun->machine->gasisr.maybe` only when the ISR body avoids constructs GAS cannot safely analyze.
  - `avr_pass_recompute_notes` exists solely to rerun note/dataflow analysis late, before CFG teardown.
- Outside the pass classes, `avr_split_fake_addressing_move` and `avr_split_ldst` are callable helpers used by machine descriptions/splits to reshape memory operations into forms the later passes can fuse or the hardware can actually execute.
- The file ends with factory functions `make_avr_pass_*`, which are the external creation points used by the pass manager and referenced from `avr-passes.def`.

## Dependencies
- Core GCC RTL/backend headers dominate the include list: `rtl.h`, `tree.h`, `df.h`, `cfgrtl.h`, `emit-rtl.h`, `recog.h`, `explow.h`, `tree-pass.h`, `insn-attr.h`, and `tm_p.h`.
- The file depends on AVR target globals/macros such as `AVR_TINY`, `AVR_XMEGA`, `AVR_HAVE_JMP_CALL`, `AVR_HAVE_EIJMP_EICALL`, `REG_X/Y/Z`, `FRAME_POINTER_REGNUM`, and backend-generated recognizers like `CODE_FOR_cbranchqi4_insn`.
- It includes `config/avr/ranges.h` specifically for interval reasoning in redundant-comparison elimination.
- Logging depends on `avr_dump`, `avr_fdump`, and `dump_file`, which come from declarations in `avr-protos.h` and implementations elsewhere.
- Many routines require valid dataflow chains (`df_analyze`, `DF_REG_USE_CHAIN`, `reg_used_between_p`, `reg_set_between_p`) and recognized insns (`recog`, `extract_insn`, `valid_insn_p`).

## Integration Points
- This file is the implementation side of the pass declarations exported in `avr-protos.h` and scheduled by `avr-passes.def`.
- `avr_split_fake_addressing_move`, `avr_split_shift`, `avr_split_shift_p`, `avr_split_ldst`, `avr_casei_sequence_check_operands`, and `avr_shift_is_3op` are externally visible hooks intended for AVR machine-description patterns and splitters.
- `avr_pass_pre_proep` writes `cfun->machine->gasisr.maybe`, which downstream prologue/epilogue generation consumes when `-mgas-isr-prologues` is enabled.
- `avr_pass_recompute_notes` exists to support later AVR code that relies on accurate `REG_DEAD` and related notes, explicitly including `reg_unused_after()` and branch offset computations.
- `avr_pass_fuse_add` updates `func->machine->n_avr_fuse_add_executed` and the global `n_avr_fuse_add_executed`, which other splitting logic uses to gate legality/timing.

## Risks
- Much of the file assumes very specific RTL shapes. Comments explicitly note that if upstream expanders or earlier passes change those shapes, optimizations are skipped or, in some cases, GCC aborts with `fatal_insn` or `internal_error`.
- Several transformations pseudo-delete insns with `SET_INSN_DELETED` after emitting replacements. Incorrect dataflow, stale notes, or broken label accounting would be high-risk because this code rewrites control flow and addressing late in the pipeline.
- `avr_pass_ifelse` manipulates branch targets and CFG edges directly. Mis-handling `LABEL_NUSES`, barriers, or fallthrough assumptions would cause miscompiled control flow.
- Address-mode fusion around frame pointer uses special-case volatility and CFA adjustment logic. The comments indicate prior issues with later passes such as `.dse2` not understanding local FP mutations.
- `avr_pass_split_nzb` treats failure to split as compiler-internal corruption, so mismatches between insn attributes and splitter support are build-breaking.
- The shift splitters depend on exact AVR mode/register constraints and scratch-register expectations. A mismatch between the C++ helper and machine-description alternatives would likely generate invalid RTL.

## Test/Build Signals
- The file contains strong internal validation signals:
  - `valid_insn_p` checks after emission.
  - `gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`.
  - `fatal_insn` and `internal_error` on impossible or unsupported states.
- Several passes re-run dataflow or request post-pass verification with `TODO_df_verify`, which is a strong sign that correctness depends on GCC's RTL verification machinery.
- Diagnostic breadcrumbs are built in through `dump_file` and `avr_dump`, making `-fdump-rtl-*` style debugging the intended inspection path.
- No standalone tests or build scripts live in this file. The practical build signal is whether GCC can still recognize emitted insns, verify dataflow, and compile AVR RTL sequences without triggering the assertions and ICE paths described above.
