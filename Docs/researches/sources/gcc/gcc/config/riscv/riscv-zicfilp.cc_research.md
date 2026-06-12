# Research: sources/gcc/gcc/config/riscv/riscv-zicfilp.cc

## Purpose

This file implements a late RTL pass that inserts RISC-V forward-control-flow-integrity landing-pad instructions for the `ZICFILP` feature. The pass protects indirect branch targets by ensuring that functions callable indirectly, preserved labels, non-local goto targets, and certain save/restore entry points begin with `LPAD` checks. On hardware that enforces the extension, indirect branches must land on these instructions or the CPU faults; on hardware without enforcement they behave as NOP-like markers.

## Important APIs/Data Structures

- `pass_data_insert_landing_pad`
  Describes the RTL pass metadata. The pass is named `"zisslpcfi"` and uses the machine-dependent timevar bucket `TV_MACH_DEP`.
- `is_interrupt_handler_p(tree type)`
  Helper that checks `TYPE_ATTRIBUTES` for the `"interrupt"` attribute so interrupt handlers can be excluded from function-entry LPAD insertion.
- `rest_of_insert_landing_pad()`
  Core transformation routine. It walks basic blocks and emits alignment and landing-pad RTL around qualifying labels and save/restore instructions, then handles function-entry insertion for indirectly callable functions.
- `pass_insert_landing_pad`
  `rtl_opt_pass` subclass with:
  - `gate(function *)` returning `is_zicfilp_p()`
  - `execute(function *)` dispatching to `rest_of_insert_landing_pad()`
- GCC/backend objects used directly
  - `cgraph_node::get(cfun->decl)` and `only_called_directly_p()`
  - RTL emission helpers `emit_insn_before`, `emit_insn_after`, `emit_move_insn`
  - target pattern generators `gen_lpad_align()` and `gen_lpad(const0_rtx)`
  - target macro `RISCV_CALL_ADDRESS_LPAD(Pmode)`

## Control Flow

`make_pass_insert_landing_pad` constructs the pass object. When the GCC pass pipeline reaches it:

1. `gate()` checks `is_zicfilp_p()`. If the target feature is disabled, the pass does nothing.
2. `execute()` calls `rest_of_insert_landing_pad()`.
3. `rest_of_insert_landing_pad()`:
   - starts the machine-dependent timevar
   - iterates over every basic block and every instruction from `BB_HEAD` through `BB_END`
   - for each instruction:
     - if it is a label with `LABEL_PRESERVE_P` or the block has `BB_NON_LOCAL_GOTO_TARGET`, emit `gen_lpad_align()` before the label and `gen_lpad(const0_rtx)` after it
     - if it is `CODE_FOR_gpr_save`, initialize `RISCV_CALL_ADDRESS_LPAD(Pmode)` to zero, emit `lpad_align` before the save, and emit `lpad` after it
     - if it is `CODE_FOR_gpr_restore`, clear `RISCV_CALL_ADDRESS_LPAD(Pmode)` with a move to zero
   - queries the current function's call graph node
   - if the function is not `only_called_directly_p()` and is not an interrupt handler, inserts a function-entry `lpad` before the first instruction in the first real basic block
   - stops the timevar and returns `0`

The pass intentionally runs late, before branch shortening, so the emitted label-adjacent landing-pad instructions participate in final code layout.

## Dependencies

- GCC RTL / pass / CFG infrastructure:
  `rtl.h`, `cfgrtl.h`, `tree-pass.h`, `output.h`, `rtl-iter.h`
- GCC frontend/middle-end metadata:
  `tree.h`, `gimple.h`, `attribs.h`, `cgraph.h`, `stringpool.h`
- Target/backend headers:
  `backend.h`, `target.h`, `tm_p.h`, `emit-rtl.h`
- Target-specific predicates and generators:
  `is_zicfilp_p`, `gen_lpad_align`, `gen_lpad`, `RISCV_CALL_ADDRESS_LPAD`, and machine description codes such as `CODE_FOR_gpr_save` and `CODE_FOR_gpr_restore`

The pass depends on the RISC-V backend having defined RTL patterns for LPAD emission and save/restore recognition.

## Integration Points

- Registered via `make_pass_insert_landing_pad`, returning an `rtl_opt_pass`.
- Uses CFG structure and label flags to protect indirect jump targets such as jump-table destinations, non-local gotos, and externally referenced labels.
- Consults callgraph information so function-entry LPAD emission is limited to functions that may be reached indirectly.
- Interacts with target save/restore expansion by annotating `gpr_save`/`gpr_restore` points and maintaining `RISCV_CALL_ADDRESS_LPAD`.
- Excludes interrupt handlers from function-entry landing-pad insertion through tree attribute lookup, which ties backend hardening logic to language-level attributes.

## Risks

- The implementation assumes the first executable basic block after `ENTRY` is the right place for the function-entry `lpad`; unusual CFG shapes or empty entry blocks must still satisfy that assumption.
- It relies on `only_called_directly_p()` for deciding whether a function needs entry protection. If callgraph knowledge is incomplete or conservative, the pass may over-insert or under-insert LPADs.
- Label handling is intentionally broad: preserved labels and deleted-note labels referenced indirectly are treated as possible branch targets. Any mismatch between label metadata and actual indirect targetability could affect coverage.
- The save/restore handling mutates `RISCV_CALL_ADDRESS_LPAD(Pmode)` around `gpr_save`/`gpr_restore`; backend changes to those patterns would require synchronized updates here.
- There is no explicit deduplication logic in the file. If earlier passes or target hooks also emit LPAD-like sequences in the same locations, overlap would need to be resolved elsewhere.

## Test/Build Signals

- Build signal is primarily successful backend compilation with valid `gen_lpad_align`, `gen_lpad`, `CODE_FOR_gpr_save`, and `CODE_FOR_gpr_restore` references.
- Because the pass uses ordinary RTL emission helpers, failures are likely to appear as machine description build breaks or malformed RTL if the target patterns drift.
- The source comments describe the intended protected target classes: indirectly callable functions, jump-table targets, non-local gotos, and preserved labels. Targeted GCC tests for those control-flow forms are the natural regression signal.
- Time accounting is explicit via `timevar_push/pop(TV_MACH_DEP)`, so performance changes would show up in GCC pass timing output.
