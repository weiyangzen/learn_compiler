# Research: sources/gcc/gcc/regcprop.cc

## Purpose
`regcprop.cc` implements forward copy propagation for hard registers at RTL level. Its goal is to reduce false dependencies created by reload or later hard-register moves, simplify redundant instructions, and improve scheduling freedom while preserving debug info and frame-related semantics.

## Important APIs/Data Structures
- `queued_debug_insn_change`: deferred replacement record for `DEBUG_INSN`s so debug updates do not accidentally extend live ranges before a real use.
- `value_data_entry`: per-hard-register tracking record with:
  - `mode`
  - `oldest_regno`
  - `next_regno`
  - `frame_related`
  - `debug_insn_changes`
- `value_data`: fixed-size table `e[FIRST_PSEUDO_REGISTER]` plus `max_value_regs` and `n_debug_insn_changes`.
- Core mutation/query helpers:
  - `kill_value_one_regno`, `kill_value_regno`, `kill_value`
  - `set_value_regno`, `copy_value`, `init_value_data`
  - `find_oldest_value_reg`, `replace_oldest_value_reg`
  - `replace_oldest_value_addr`, `replace_oldest_value_mem`
  - `maybe_mode_change`, `mode_change_ok`
  - `apply_debug_insn_changes`, `free_debug_insn_changes`
  - `copyprop_hardreg_forward_1`
- Pass glue:
  - `copyprop_hardreg_forward_bb_without_debug_insn`
  - `pass_cprop_hardreg`
  - `make_pass_cprop_hardreg`

## Control Flow
The pass tracks equivalence classes of hard registers as singly linked chains rooted at the oldest surviving copy of a value. `init_value_data` starts with every hard reg invalid. As insns are processed, kills from clobbers, overlaps, earlyclobbers, autoinc forms, dead outputs, calls, and notes invalidate affected value chains. Plain register copies feed `copy_value`, which links destination regs into the source chain when mode/overlap/endianness/frame-related constraints permit it.

`copyprop_hardreg_forward_1` performs the main basic-block walk. It skips or separately queues debug updates, deletes trivial noop moves and obviously dead stores, extracts operand constraints, then tries to replace inputs, memory addresses, and move sources with the oldest compatible live copy. Special handling exists for register moves to allow substitutions across register classes when the target cost does not increase. All replacements go through `validate_change`/`apply_change_group`, after which `df_insn_rescan` refreshes dataflow.

Call handling is explicit: the pass reads `CALL_INSN_FUNCTION_USAGE`, preserves return-value sets, and kills any live register that the callee ABI may clobber. After each real insn, `note_stores` updates kill information and successful register-to-register copies extend value chains. The function-level `execute` method allocates one `value_data` per basic block, analyzes DF notes, runs a first pass over all blocks, then repeats for up to 2 or 3 passes using worklists of changed blocks. Deferred debug substitutions are applied either when a later real use appears or at block end if the relevant register is live out.

## Dependencies
- RTL and recognition infrastructure: `rtl.h`, `rtl-iter.h`, `emit-rtl.h`, `recog.h`, `addresses.h`.
- Dataflow and CFG support: `df.h`, `cfgrtl.h`, `cfgcleanup.h`.
- Target/ABI hooks: `target.h`, `function-abi.h`, `insn-config.h`, `regs.h`, `tm_p.h`.
- Diagnostics/checking: `diagnostic-core.h`.
- Pass framework: `tree-pass.h`.

## Integration Points
- Exposed block-local helper `copyprop_hardreg_forward_bb_without_debug_insn` is declared in `regcprop.h` and used outside the full pass, currently for shrink-wrapping according to the in-file comment.
- Relies on DF note accuracy and explicitly reruns `df_analyze` to normalize `REG_UNUSED`/`REG_DEAD` behavior with and without debug info.
- Uses target hooks such as `register_move_cost`, `hard_regno_nregs`, `REG_CAN_CHANGE_MODE_P`, and base/index class checks to keep propagated operands legal.
- Protects DWARF/CFI generation by refusing some frame-related substitutions and by bailing when `REG_CFA_REGISTER` notes are present.
- Can trigger CFG cleanup when address propagation changes trapping behavior for non-call exceptions.

## Risks
- Correctness depends on subtle mode and overlap rules, especially for partial subregs, big-endian narrowing, stack pointer copies, and call-clobbered registers.
- Debug info preservation is nontrivial: queued debug rewrites, frame-related restrictions, and CFI-note bailouts all exist because naive propagation can break DWARF or produce invalid liveness.
- The pass updates RTL while relying on deferred DF rescans; missing rescans or mishandled deletions would poison later reasoning.
- Multi-pass propagation improves reach but increases sensitivity to worklist ordering and stale per-block state if maintenance changes are incomplete.

## Test/Build Signals
- Internal consistency checking is available through `flag_checking`, `validate_value_data`, and `debug_value_data`.
- Successful builds should preserve valid RTL after repeated `df_analyze` calls and optional CFG cleanup.
- Useful behavioral signals include deletion of noop hard-reg moves, reduced redundant copies in dumps, and unchanged debug/CFI correctness.
- The pass gates on `optimize > 0 && flag_cprop_registers`, so disabled optimization should leave it inactive.

