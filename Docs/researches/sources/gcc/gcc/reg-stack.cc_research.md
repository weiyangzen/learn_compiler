# Research: sources/gcc/gcc/reg-stack.cc

## Purpose
`reg-stack.cc` implements GCC's RTL pass that rewrites virtual stack-register usage into concrete x87-style stack discipline. It takes post-reload RTL that still treats floating-point stack registers like a flat hard-register file, substitutes real stack-relative hard register numbers, inserts swaps/pops/initialization code, and reconciles stack layouts across CFG edges.

## Important APIs/Data Structures
- `stack_def`: per-program-point model of the FP register stack, with `top`, `reg_set`, and `reg[]` describing live stack registers and their logical-to-physical ordering.
- `block_info_def`: CFG-attached state in `basic_block::aux` containing `stack_in`, `stack_out`, `out_reg_set`, `done`, and pending predecessor count.
- `stack_regs_mentioned_data`: UID-indexed cache for `stack_regs_mentioned`, used to avoid repeatedly traversing RTL trees.
- `FP_mode_reg[regno][mode]`: prebuilt hard-register RTX objects for each stack register/mode pair after conversion.
- Key transformation helpers:
  - `stack_regs_mentioned` / `stack_regs_mentioned_p`
  - `subst_stack_regs`, `subst_stack_regs_pat`, `subst_asm_stack_regs`
  - `change_stack`, `emit_pop_insn`, `emit_swap_insn`, `straighten_stack`
  - `convert_regs_entry`, `convert_regs_exit`, `convert_regs_1`, `convert_regs_2`, `convert_regs`
  - `compensate_edge`, `compensate_edges`
- Pass entry points:
  - `make_pass_stack_regs`
  - `make_pass_stack_regs_run`
  - `rest_of_handle_stack_regs`

## Control Flow
`reg_to_stack` is the top-level driver. It first checks whether any stack registers are live at all; if not, it exits early. Otherwise it runs DF note/liveness analysis, marks DFS back edges, allocates per-block `block_info`, snapshots live-in/live-out stack-register sets, creates replacement `REG` RTX nodes for floating and complex floating modes, prepares a NaN fallback for uninitialized values, and allocates the insn-mention cache.

`convert_regs` then runs the actual conversion in phases. `convert_regs_entry` inserts edge code that initializes stack registers live on entry. `convert_regs_exit` defines the required exit stack shape based on the function result. `convert_regs_2` performs a predecessor-count-driven traversal so that most blocks are processed only after predecessors have established usable stack layouts. Within each block, `convert_regs_1` chooses or synthesizes an input stack order, walks insns, updates debug insns once the starting stack is known, rewrites stack-register users through `subst_stack_regs`, and records the block's output stack.

`subst_stack_regs` handles the per-insn rewrite. It special-cases calls, inline asm, parallels, clobbers, arithmetic forms, compares, loads/stores, dead notes, and noreturn calls. `subst_stack_regs_pat` does most opcode-sensitive rewriting, including stack shuffles, death-note updates, and NaN materialization for uninitialized uses. After block-local conversion, `fixup_abnormal_edges` runs before `compensate_edges`, which inserts edge repair code via `change_stack` so every successor sees its chosen `stack_in` order. Finally, inserted edge sequences are committed and the CFG is cleaned if block-local deletions altered control flow.

## Dependencies
- RTL/dataflow infrastructure: `rtl.h`, `df.h`, `rtl-iter.h`, `emit-rtl.h`, `recog.h`, `cfgrtl.h`, `cfganal.h`, `cfgbuild.h`, `cfgcleanup.h`, `reload.h`.
- Target/backend hooks and ABI information: `target.h`, `function-abi.h`, `insn-config.h`, `regs.h`, `memmodel.h`.
- Pass framework: `tree-pass.h`.
- The implementation is compiled only under `#ifdef STACK_REGS`, so it depends on a target exposing stack-like hard registers.

## Integration Points
- Runs as the RTL `stack` conversion stage after register allocation/reload, when stack-like regs still appear with virtualized numbering.
- Consumes DF liveness and note information and rescans instructions after transformation with `df_insn_rescan_all`.
- Interacts with CFG edge insertion and cleanup machinery when stack repair code must be emitted on edges or after control-flow-affecting deletions.
- Uses `insn_callee_abi` to decide whether calls clobber stack registers.
- Treats malformed stack-using inline asm as a special integration boundary: it validates operand discipline, may delete or neutralize problematic cases, and relaxes final stack-state assertions through `any_malformed_asm`.

## Risks
- The file is highly target- and representation-sensitive: many rewrites assume x87 semantics, exact RTL note meanings, and specific operand forms.
- Inline asm handling is fragile by design; malformed stack asm can force degraded behavior and make stack liveness mismatches acceptable only under `any_malformed_asm`.
- Correctness depends on preserving stack order across blocks and edges. Any missed compensation, stale note, or unhandled opcode shape can silently corrupt physical stack mapping.
- The pass inserts code around abnormal/EH edges and deleted trapping insns; sequencing mistakes here can damage CFG invariants.
- After this pass, hard stack-reg references are no longer ordinary interchangeable hard regs, so later generic RTL transformations must not treat them like normal no-op moves.

## Test/Build Signals
- Early no-op path: if no stack regs are ever live, `reg_to_stack` returns false and no pass effects should occur.
- Assertions are strong signals of internal consistency: stack layout equality at block exit, impossible stack permutations, and unsupported situations trigger `gcc_assert`.
- Successful execution should leave DF rescannable RTL and a clean CFG after optional `cleanup_cfg`.
- Targets with stack regs should show expected inserted `fxch`/pop/init code in RTL dumps when `dump_file` is enabled.

